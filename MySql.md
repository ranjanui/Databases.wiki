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

## Tutorial
* SQL - language that database is used
* MySql - Program that understands SQL
* Mysql Server
* Table -> column, row(individual entries)
* language keywords should be capitalized, other things like table name should be in smaller case - by convention
* Every table must have a primary key
* Not case sensitive, white space and multiple lines ignored

### Import 
* mysql -u username -p database_name < file.sql;

### Export
* mysqldump -u root -p dbName tableName > output.sql //export individual table
* mysqldump -u root -p dbName > output.sql //export entire database

### Database
##### Show Databases
* show databases;

##### Use databases
* use databases;

##### create database
* create database databaseName

##### Drop database


### Table
##### Show colums of a table
* SHOW COLUMNS FROM tableName //list of columns of table tableName

#### Select
* SELECT city FROM customer //only city
* SELECT customers.city FROM customer //fully qualified name, used while we dealing with multiple table with same column name
* SELECT name, city FROM customer //name and city
* SELECT name, city, marks FROM customer //name, city and marks
* SELECT * FROM customer //all column

#### DISTINCT
* SELECT DISTINCT city FROM customer;

#### LIMIT
* SELECT city FROM customer LIMIT 10; //first 10
* SELECT city FROM customer LIMIT 10, 20; //from 11 to 20,  range

#### Sorting - ORDER BY
* SELECT name FROM customer ORDER BY name; 
* SELECT name FROM customer ORDER BY id;
* SELECT state, city, name FROM `customers` ORDER BY state, name // order by multiple criteria, first state then name
* SELECT name FROM customer ORDER BY id DESC; //descending order
* SELECT name FROM customer ORDER BY id ASC; //Ascending order (Default order)
* SELECT name FROM customer ORDER BY id DESC LIMIT 1; //highest id number
* SELECT name FROM customer ORDER BY id LIMIT 1; //lowest id number  

#### WHERE 
* Filter data
* SELECT name, id, state FROM customer WHERE id=21
* SELECT name, id, state FROM customer WHERE id!=21
* SELECT name, id, state FROM customer WHERE id<21
* SELECT name, id, state FROM customer WHERE id>21
* SELECT name, id, state FROM customer WHERE id<=21
* SELECT name, id, state FROM customer WHERE id>=21
* SELECT name, id, state FROM customer WHERE id BETWEEN 21 AND 26