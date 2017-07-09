# Commands
* Updating root password for the first time: 
```
SET PASSWORD = PASSWORD('your_new_password');
```
* Change root password: user> mysqladmin -u root password ws8dr8as3

* login to mysql
```
mysql -h hostname -u username -p
```

* mysql> create database [databasename];
* mysql> show databases;
* mysql> use databases;
* mysql> SELECT DATABASE();
* mysql> status;
* mysql> show tables;
* mysql> describe [table name];
* mysql> drop database [database name];
* mysql> drop table [table name];
* mysql> SELECT * FROM [table name];
* mysql> SELECT * FROM [table name] WHERE [field name] = "value";
* mysql> SELECT * FROM [table name] WHERE name = "Something" AND phone_number = '0123456789';
* mysql> SELECT * FROM [table name] WHERE name != "Something" AND phone_number = '0123456789' order by phone_number;
* mysql> SELECT * FROM [table name] WHERE name like "Something%" AND phone_number = '0123456789';
* mysql> SELECT * FROM [table name] WHERE name like "Something%" AND phone_number = '0123456789' limit 1,5;
* mysql> SELECT * FROM [table name] WHERE rec RLIKE "^a";
* mysql> SELECT DISTINCT [column name] FROM [table name];
* mysql> SELECT [col1],[col2] FROM [table name] ORDER BY [col2] DESC;
* mysql> SELECT COUNT(*) FROM [table name];
* mysql> SELECT SUM(*) FROM [table name];
* import sql file
```
mysql> use db_name;
mysql> SET autocommit=0 ; source the_sql_file.sql ; COMMIT ;
```
* Export file - in terminal, not in sql command line
```
c:/ mysqldump -u root -p password dbName > filename.sql
```