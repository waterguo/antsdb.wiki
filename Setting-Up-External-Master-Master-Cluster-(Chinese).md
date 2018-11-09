对于低延迟的使用场景，AntsDB 可以配置成双主，完全消除主从配置下的切换延迟。配置双主可以用以下命令操作

**`.add external master node endpoint='<endpoint>' user='<user name>' password='<password>' load='true|false'`**

该命令会加入一个新的主节点进入集群。<endpoint> 定义了目标数据库的位置，由域名和端口号组成。例如 dbserver:3306.

如果需要在目标节点复制当前节点内容，可以使用参数 load='true'

**`select * from antsdb.cluster_status`**

查看当前集群状态。例如:

```
+---------------+-------+------------------+--------------+--------+
| ENDPOINT      | STATE | SERVER_ID        | LOG_POINTER  | GOSSIP |
+---------------+-------+------------------+--------------+--------+
| antdb-1:33333 | NULL  | 4753363789256101 |         NULL | NULL   |
| antdb:33333   | LIVE  |  868454051068627 | 481232622214 | NULL   |
+---------------+-------+------------------+--------------+--------+
```

**`.delete node '<endpoint>'`**

从当前集群删除节点