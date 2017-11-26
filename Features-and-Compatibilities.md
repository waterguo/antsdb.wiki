AntsDB is wire compatible with MySQL 5.5/5.6/5.7. It uses the same network protocol and SQL syntax. Many MySQL applications can run without any changes. Below is a subset of applications that works with AntsDB

* [DBeaver](http://dbeaver.jkiss.org): popular Java based database front-end 
* [SQuirreL SQL](http://squirrel-sql.sourceforge.net): popular Java based database front-end 
* [MySQL Workbench](https://www.mysql.com/products/workbench/): official mangement console for MySQL
* [SonarQube](https://www.sonarqube.org): popular open source code quality control software
* [phpMyAdmin](https://www.phpmyadmin.net): popular web based management console for MySQL
* [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki): popular content management software used by Wikipedia
* [mysql](https://dev.mysql.com/doc/refman/5.7/en/mysql.html) command line
* [mysqldump](https://dev.mysql.com/doc/refman/5.7/en/mysqldump.html) command line
* [IBM InfoSphere Data Replication](https://www.ibm.com/us-en/marketplace/infosphere-data-replication)

The following section is the detailed list of MySQL features supported by AntsDB

### DDL

* CREATE TABLE
* DROP TABLE
* TRUNCTE TABLE
* CREATE DATABASE
* DROP DATABASE
* ALTER TABLE
* CREATE INDEX
* DROP INDEX

### DML

* INSERT
* UPDATE
* DELETE
* SELECT
* COMMIT
* ROLLBACK
* LOCK TABLE
* UNLOCK TABLES
* LOAD DATA INFILE

### Misc. Statements

* SET
* SHOW CHARSET
* SHOW COLLATION
* SHOW COLUMNS
* SHOW CREATE TABLE
* SHOW DATABASES
* SHOW ENGINES
* SHOW INDEX
* SHOW PROCESSLIST
* SHOW TABLE STATUS
* SHOW TABLES
* SHOW VARIABLES
* USE

### Constraints

* Unique index
* Non-unique index
* Full text index
* Foreign key (partial support)

### Other MySQL features

* Table lock
* Row lock
* Read committed isolation
* Auto commit
* Manual commit/rollback
* ACID
* Inner join
* Outer join
* JDBC4 compliance
* SQL92 compliance

### Functions

* abs
* adddate
* concat
* curdate
* current_user
* connection_id
* database
* date_add
* date_format
* date_sub
* elt
* empty_clob
* field
* find_in_set
* from_unixtime
* hex
* if
* length
* left
* locate
* lower
* month
* now
* rand
* round
* subdate
* substring_index
* totimestamp
* to_base64
* to_timestamp
* trim
* unix_timestamp
* user
* upper
* version
* weekday
* year
* avg
* count
* group_concat
* max
* min
* sum

### Drivers

* MySQL connector JDBC driver
* MySQL ODBC driver
* PHP driver