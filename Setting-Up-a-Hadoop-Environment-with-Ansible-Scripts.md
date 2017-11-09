Setting up a Hadoop environment can be really painful. This guide will automate most of installation steps using [Ansible](https://en.wikipedia.org/wiki/Ansible_(software)) scripts. At the end, it will produce a working Hadoop in pseudo mode for testing and development purpose. It will include the following components

* HDFS
* Spark
* Hive
* HBase
* Hue

### 1. Check Requirements ###

* 4 GB memory
* Centos 7.x
* 10 GB storage
* Root privilege of the Operating System
* Following steps must be taken as the <b>root</b> user

### 2. Naming Your Server ###

Make sure you have a domain name for you machine. <b>DO NOT</b> use localhost. If you don't have a domain name or your have a dynamic IP, follow the steps below

1. Use command `ip addr` to find out your IP address
2. Add an entry to `/etc/hosts` with the IP found in step 1 and assign a name 

### 3. Install Ansible and Utilities ###

1. Install <b>Ansible</b> using command `yum install ansible`
2. Install <b>wget</b> using command `yum install wget`

### 4. Automated Install ###

1. Download cdh5-hadoop-pseudo.yml using command `wget https://raw.githubusercontent.com/waterguo/antsdb/master/tools/hadoop-pseudo/cdh5-hadoop-pseudo.yml`
2. Download cdh5-hbase-pseudo.yml using command `wget https://raw.githubusercontent.com/waterguo/antsdb/master/tools/hadoop-pseudo/cdh5-hbase-pseudo.yml`
3. Download cdh5-hue.yml using command `wget https://raw.githubusercontent.com/waterguo/antsdb/master/tools/hadoop-pseudo/cdh5-hue.yml`
4. Install HDFS using command `ansible-playbook -i localhost, -c local cdh5-hadoop-pseudo.yml`
5. Install HBase using command `ansible-playbook -i localhost, -c local cdh5-hbase-pseudo.yml`
6. Install Hue using command `ansible-playbook -i localhost, -c local cdh5-hue.yml`

### 5. Check the Environment ###

* Hue: `http://<domain name>:8888`
* Data Node UI: `http://<domain name>:50075`
* Name Node UI: `http://<domain name>:50070`
* HBase Master UI: `http://<domain name>:60010`
* HBase Region Server UI: `http://<domain name>:60030`
* Yarn Resource Manager UI: `http://<domain name>:8088`
* Yarn Node Manager UI: `http://<domain name>:8042`