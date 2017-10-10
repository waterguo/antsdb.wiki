AntsDB can run with or without HBase. When it runs with HBase backed storage, all data will be saved in HBase and local storage is used as a cache that stores more recent data used by the end user. When AntsDB runs without HBase, all data is saved locally. The running mode cannot be altered after AntsDB initialization. Changing the mode might cause data loss. Setting **_humpback.storage-engine**_ is used to determine the running mode

AntsDB configuration file - **_conf.properties_** - is located under **_conf_** folder. It is a plain text file. It can be edited using any text editor.

Below is the list of settings

**_fish.port_** : the port AntsDB is listening on. Default is **_3306_**, same as MySQL

**_netty.worker.pool.size_** : size of the thread pool. Default is number of available CPU cores times 2

**_humpback.storage-engine_** : can be set to **_hbase_** or left empty. Default is empty, meaning running without HBase

**_hbase.zookeeper.quorum_** : hbase quorum name. Only required if **_humpback.storage-engine_** is set to **_hbase_**

**_hbase_compression_codec_** : compression algorithm used in HBase, can be **_GZ_**, **_LZO_**, **_LZ4_** or **_SNAPPY_**. Default is **_GZ_** which is a built-in in HBase. **_SNAPPY_** is recommended for the best performance but it requires additional library being installed in HBase installation