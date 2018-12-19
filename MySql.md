### Adding/removing users
* CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
* GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
* FLUSH PRIVILEGES;
```
--------------------
 List Of PRIVILEGES
--------------------
ALL PRIVILEGES- as we saw previously, this would allow a MySQL user full access to a designated database (or if no database is selected, global access across the system)
CREATE- allows them to create new tables or databases
DROP- allows them to them to delete tables or databases
DELETE- allows them to delete rows from tables
INSERT- allows them to insert rows into tables
SELECT- allows them to use the SELECT command to read through databases
UPDATE- allow them to update table rows
GRANT OPTION- allows them to grant or remove other users' privileges
```

* GRANT type_of_permission ON database_name.table_name TO 'username'@'localhost';
* REVOKE type_of_permission ON database_name.table_name FROM 'username'@'localhost';
* SHOW GRANTS FOR 'techonthenet'@'localhost';
* DROP USER 'username'@'localhost';
* SELECT User FROM mysql.user;

### 1364 Error
* SHOW VARIABLE LIKE 'sql_mode';
* SET GLOBAL sql_mode='';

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
* SELECT name, id, state FROM customer WHERE state='CA'
* SELECT name, id, state FROM customer WHERE state='CA' AND city='Hollywood'
* SELECT name, id, state FROM customer WHERE state='CA' OR city='Hollywood'

#### IN and NOT IN
* used in place of multiple or statement
* SELECT name, id FROM customer WHERE state='CA' or state='NC' or state='NY'
* SELECT name, id FROM customer WHERE state IN ('CA', 'NC', 'NY') ORDER BY state

#### wild cards - LIKE (%, _)
* SELECT name FROM items WHERE name LIKE 'New%' //starts with New
* SELECT name FROM items WHERE name LIKE '%computer%' //contains computer word
* SELECT name FROM items WHERE name LIKE 'h%d' //starts with h and ends with d
* SELECT name FROM items WHERE name LIKE '_ boxes of frog' //match with only one character
* SELECT name FROM items WHERE name LIKE '% boxes of frog' //match with any number of character

#### Regular Expression - REGEXP
* SELECT name FROM items WHERE name REGEXP 'new' //contains word new
* SELECT name FROM items WHERE name REGEXP '.new' //single character before new
* SELECT name FROM items WHERE name REGEXP 'gold|car' //or - gold or car
* SELECT name FROM items WHERE name REGEXP '[12345] boxes of frog'
* SELECT name FROM items WHERE name REGEXP '[^12345] boxes of frog'
* SELECT name FROM items WHERE name REGEXP '[1-5] boxes of frog' 

#### Custom Column
* SELECT CONCAT(city, ', ', state) from customers
* SELECT CONCAT(city, ', ', state) AS address from customers
* SELECT name, cost from items;
* SELECT name, cost, cost-1 AS sale from items; //using custom column

#### Function
* SELECT name, UPPER(name) FROM customers;
* SELECT cost, SQRT(cost) AS sqrt FROM items;

**Aggregate function** - single output
* SELECT AVG(cost) FROM items;
* SELECT SUM(cost) FROM items;
* SELECT COUNT(name) FROM items WHERE seller_id=6
* SELECT AVG(cost) FROM items WHERE seller_id=6

**Several Aggregate function at once**
* SELECT COUNT(*) AS item_count, MAX(cost), AVG(cost) FROM items WHERE seller_id=12

#### GROUP BY
* SELECT seller_id, COUNT(*) AS items_count FROM items GROUP BY seller_id
* SELECT seller_id, COUNT(*) AS items_count FROM items GROUP BY seller_id HAVING COUNT(*)>=3 //HAVING is similar to where but used with GROUP BY
* SELECT seller_id, COUNT(*) AS items_count FROM items GROUP BY seller_id HAVING COUNT(*)>=3 ORDER BY items_count
* SELECT seller_id, COUNT(*) AS items_count FROM items GROUP BY seller_id HAVING COUNT(*)>=3 ORDER BY items_count DESC

#### Sub query
* SELECT name, cost FROM items WHERE cost>(SELECT AVG(cost) FROM items)
* SELECT name, cost FROM items WHERE cost>(SELECT AVG(cost) FROM items) ORDER BY cost
* SELECT name, cost FROM items WHERE cost>(SELECT AVG(cost) FROM items) ORDER BY cost DESC

* SELECT name, MIN(cost) FROM items WHERE name LIKE '%boxes of frog%' AND seller_id IN(SELECT seller_id FROM items where name LIKE '%boxes of frog%')


##### reset root password
```
mysql> sudo /etc/init.d/mysql stop
mysql> sudo mysqld --skip-grant-tables &
mysql> UPDATE mysql.user SET Password = PASSWORD('YOURNEWPASSWORD') WHERE User = 'root';
mysql> FLUSH PRIVILEGES;
mysql> exit;
mysql> sudo /etc/init.d/mysql start
```

##### creating new user
```
mysql> CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';
mysql> GRANT ALL PRIVILEGES ON database.table TO 'user'@'localhost';
mysql> GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost';
mysql> GRANT SELECT, INSERT, DELETE, CREATE, UPDATE ON database.* TO 'user'@'localhost';
mysql> FLUSH PRIVILEGES;
mysql> DROP USER 'user'@'localhost'
mysql> SELECT User, Host, Password FROM mysql.user //list all users

ALL PRIVILEGES – grants all privileges to the MySQL user
CREATE – allows the user to create databases and tables
DROP - allows the user to drop databases and tables
DELETE - allows the user to delete rows from specific MySQL table
INSERT - allows the user to insert rows into specific MySQL table
SELECT – allows the user to read the database
UPDATE - allows the user to update table rows

mysql> SHOW GRANTS FOR 'user'@'localhost';
```