* 缓存问题

OBS - object based storage 是当前非常流行的文件存储技术，具体实现包括 amazon s3, alibaba oss 等，hadoop 组件 hdfs 也可以当作 OBS 的一种。下文主要阐述 AntsDB 使用 OBS 作为数据库存储层的机制。

# 数据构架
数据在 AntsDB 内部有 3 个储存地: LSM 是数据库日志，是按照操作顺序写入的用户数据更改操作; cache 用来存放最近用户经常读写的数据，避免平凡的 OBS 读写，降低延迟; obs cache 用来保存最近用过的 parquet 文件，避免频繁访问高延迟的 obs; OBS 指的是数据最终存放地，也就是 AWS S3.

因此复制数据流直接从 LSM 流向 obs cache, 生成新的 parquet 文件，最终上传到 OBS. 而读数据流会首先把 parquet 文件从 OBS 下载到本地，存放在 obs cache, 然后分解成行数据以后再存放在 cache, 最后返回给用户调用。

```
+-------+          +-----------+   read    +-------------+       +-------+
|  LSM  |          |   cache   |<----------|  obs cache  |<----->|  OBS  |
+-------+          +-----------+           +-------------+       +-------+
    |                                             ^
    +---------------------------------------------+
                  replication data flow
```
# 模块构架
为了实现以上流程，我们需要如下模块

### 数据流复制合并模块
1. TableMerger, 负责合并来自一个表的所有更新
1. PartitonMerger，负责合并输入数据更新到一个目的分区
1. Defragmenter，合并 2 个过小的分区到一个分区，解决碎片化问题。可以在 replication flush() 方法最后执行，不需要每次执行。

### obs cache 文件缓存管理

* obs cache 文件保存在 antsdb/obs-cache 目录
* 必须保证线程安全，参见线程构架

1. ObsCache OBS cache 管理
1. ObsFileReference 用来跟踪 cache 里面的文件

### obs 协议模块

用来分别实现不同 obs 的上传，下载，列表等操作. 

* 协议必须能够以事务为单位进行上传

1. ObsProvider， 抽象类，定义 OBS 的基本功能
	1. HdfsProvider
	1. S3Provider
1. UploadSet, 定以一个数据上载的文件集
1. UploadAction, 抽象类, 定义当个文件上载的功能
	1. ActionUploadFile, 上载一个文件
	2. ActionDeleteFile, 删除一个文件
	3. ActionDeleteFolder， 删除一个文件以及下面的所有文件	

# 线程构架
```
+----------------+       +----------------------+        +--------------------+
|  user threads  |       |  replication thread  |        |   upload threads   |
+----------------+       +----------------------+        +--------------------+
         |                          |                               | 
         |                          |                               |
         |   read/write             |  read/write                   | read
         v                          v                               v
      +----------------------------------------------------------------+
      |                         obs cache                              |
      +----------------------------------------------------------------+
```
obs cache 是核心数据结构，必须能够保证在多线程高并发的情况下保证正确有效的工作

user threads 指的是由最终用户发起的业务线程，可能会导致 obs cache 的读写操作，比如说数据及不在 antsdb cache 也不在 obs cache, 这时候就需要去 obs 找到对应文件下载到本地

replication thread 只有一个线程，由 antsdb 核心启动，用来往 obs 推送数据. 改流程可能会引发输入数据和历史数据的合并操作，如果历史数据不在 obs cache, 还会触发文件下载操作，所以会读写 obs cache

upload threads 用来上载合并完成以后生成的文件，如果改逻辑放在 replication thread 会引起性能问题。所以独立出来。

为了保证在高并发的情况下保证最高稳定性，所有的文件操作遵循 immutable design pattern. 也就是说一个文件名只会写一次，永远不会覆盖。为了实现该思想，文件命名采用以下规则

* 分区表文件 `<table name>-<table id>-<version>.json`
* 数据文件目录名 `<table name>-<table id>`
* 数据文件 `<table id>-<partition id>-<version id>.par`
* partition id 是一个唯一递增整数, 用来标示拆表以后的某一确定键值范围
* version 是一个唯一递增整数，用来标示合并操作以后同一键值的不同版本
* 除非在文件上载过程中，否则一个 partition 之下只能存在一个 version

# 核心流程
## 启动流程
1. 在 obs 找 syncparm.json 检验 instance id. 报错如果检验不通过
1. 在 obs 找 upload-set.json。如果找到，进入奔溃流程
1. 清空 antsdb/obs-cache, 保证 obs-cache 和 obs 里面的文件同步

## 关闭流程
1. 清空上传队列
1. 如果文件正在上传，等 2 秒，争取上传能够结束
1. 2 秒以后无论如何都返回

## 复制合并流程
```
monitor table 1 for database action
           +------------------------------+
      +--->| table delete ?               |--+
      |    +------------------------------+  |
      |                   |   yes            |
      |                   v                  |
      |    +------------------------------+  |
      |    | add delete table action      |  |
      |    | to uploader set              |  |
      |    +------------------------------+  |
      |                   |                  |
      |                   +<-----------------+
      |                   v                  
      |    +------------------------------+
      |    | update from a new table  ?   |--+
      |    +------------------------------+  |
      |                   | yes              |
      |                   v                  |
      |    +------------------------------+  |
      |    | close current table merger   |  |
      |    +------------------------------+  |
      |                   |                  |
      |                   v                  |
      |    +------------------------------+  |
      |    | create new table merger      |  |
      |    +------------------------------+  |
      |                   |                  |
      |                   +<-----------------+
      |                   v
      |    +------------------------------+
      |    | send the update to merger [A]|
      |    +------------------------------+
      |                   |
      +-------------------+
```
```
      +------------------------------+
      |              [A]             |
      +---------------+--------------+
                      |
      +------------------------------+
      | is the update in current     |
      | partition merger?            +----+
      +---------------+--------------+    |
                      | no                |
      +---------------v--------------+    |
      |close current partition merger|    |
      +---------------+--------------+    |
                      |                   |
      +---------------+--------------+    |
      | is partition full?           |    |
      +---------------+--------------+    |
                      |                   |
      +---------------+--------------+    |
+---->+ split partition              |    |
|     +---------------+--------------+    |
|                     |                   |
|     +---------------+--------------+    |
|     | create a new partition merger|    |
|     +---------------+--------------+    |
|                     |                   |
| yes +---------------+--------------+    |
+-----+ is partition full?           +<---+
      +---------------+--------------+
                      |
      +---------------v--------------+
      | send the update to merger    |
      +------------------------------+
```
## 删表流程
删表流程在 2 个线程异步发生

user thread
1. api 调用通知删表
2. 将表设置为删除，就是软删除

replication thread
1. 监控表 0 的 update
1. 如果有 update 操作，查看 delete_mark 列
1. 如果 delete_mark = 1, 将删表操作放入 upload-set

## 建库流程
1. 在  replication thread 监控表 1 的 insert
1. 如果有 insert 操作，将建库操作放入 upload-set

## 删库流程
1. 在  replication thread 监控表 1 的 delete
1. 如果有 delete 操作，将删库操作放入 upload-set

## 崩溃恢复
该流程的主要目的是如果上传过程中崩溃，恢复 obs 的数据一致性
1. 打开 upload-set.json
1. 确认新增文件是否全部在 obs 里面存在并且检验文件长度
1. 如果有缺少文件，删掉所有新增文件以及 upload-set.json， 返回
1. 如果新增文件全部存在，根据 upload-set.json, 删除不应该存在的文件
1. 更新 syncparam.json
1. 删除 upload-set.json

## 上传流程
1. 先上传 upload-set.json
1. 等待 upload-set.json 结束
1. 上传所有新的文件
1. 等待
1. 删除文件
1. 等待
1. 更新 syncparam.json
1. 等待
1. 删除 upload-set.json
1. 如果以上步骤任何一步失败，等待一定时间以后重复。
