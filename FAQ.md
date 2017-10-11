### How to import data into AntsDB?

Data can be imported into AntsDB using the official `mysql` command line from MySQL. To prepare the database dump file, please run the command line below on your MySQL database

`mysqldump —default-character-set=utf8 —hex-blob -r <file_name>`

Use the following command line to import the dump into AntsDB

`mysql -h 127.0.0.1 <database name> < <dump file>`