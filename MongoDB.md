## Overview
* Open source
* developed by 10gen
* agile database, dynamic schema
* high scalability, high performance
* Document Oriented Storage
* Object Oriented
* Written in C++
* full index support
* High Availability
* Auto Sharding
* Easy querying
* Native Map Reduce
* supported with Grid SF

## Key features
* Powerful
* Easy to use
* Speed/scaling
* Flexibility
* JSON Data Model with Dynamic schema

## Licence
* Free Software Foundation - MongoDB
* Commercial Licences - MongoDB Enterprise - Premium - $5000 / Enterprise - $7500

## Use Cases
* CMS, Big Data Solution, Mobile Apps etc

## MongoDB Tools
* Core Process - mongod > mongos > mongo
* window services mongodb.exe > mongos.exe
* Binary Import / Export tool - mongodump > mongorestore > bsondump > mongooplog
* Data Import / Export - mongoimport > mongoexport
* dignostic tools - mongostat > mongotop > mongosniff > mongopref
* GridFS - monogofiles

## MongoDB Database
* mongod - is primary daemon process for MongoDB system
* Database is a physical container for collection
* A single MongoDB server typically has multiple databases
* Each database gets its own set of files on the file system.
* It handles data requests, manages data format and performs background operations.

### MongoDB Collection
* collection is a group of MongoDB documents
* equivalent to RDBMS tables.
* A collection exist within a single database
* collection do not enforce a schema
* all document in a collection are of similar or related purpose

### MongoDB Documents
* a set of key-value pairs
* Documents have dynamic schema

### Terminology
Database - Database
Table - Colection
Tuple/Row - Document
Column/Attribute/Variable - Field
Table Join - Emnedding/Linking Documents

Primary Key - Primary Key(Default key is _id)
Mysqld/Oracle - mongod
mysql/sqlplus - mongo

### JSON
* JavaScript Object Notation
* lightweight data interchange format
* Easy for human to read and write
* easy for machine to parse and generate
* Object + Array -> JSON Structure

### BISON
* Binary Javascript Object Notation
* for different types of data to store like audio/video file
* support embedding the documents and arrays in other documents
* Internally stores data in binary format

## Installation
### Window
* download package
* install it
* by default the db stores in data/db directory, if it is there create it
* if you want to store database in another folder **mongod --dbpath c:/module1/database**
* run mongod
* run mongo

### Window - mongodb as a service
* step:1 - check OS bit **wmic os get osarchitecture**
* step:2 - go to www.mongodb.org/downloads
* step:3 - go to mongoDB bin directory
c:\> cd mongodb
c:\mongodb> cd bin
c:\mongodb\bin> dir
* step:4 - create a directory for mongoDB data file and logfiles, both are necessary if you are going to install mongodb as a service
c:\mongodb\> md data 
c:\mongodb\> cd data 
c:\mongodb\data> md db
c:\mongodb> md logs

* step:5 -Install mongod.exe with some inline params **mongod.exe --dbpath c:\mongodb\data\db --logpath c:\mongodb\log\mongo.log --install** (for install option to be succeed we need to provide logpath, check MongDB service is now created)

* step:6 - to start mongodb services- **net start MongoDB**
* step:7 - to stop mongodb services- **net stop MongoDB**
* step:8 - to remove mongodb services- **mongod.exe --remove**


### Run through config file
```
//save as configuration.cfg
dbpath=c:\data\db
logpath=c:\data\log\mongo.log
bind_ip=HP
port=27017
logappend=true
```
* **mongod --config c:\module1\configuration.cfg**

### Installation on Linux 
* Go to terminal
* Login as root user - **su**
* Check OS Build - **uname -m**
* download tar file of mongodb
* create a user - useradd user1
* create password for that user - **passwd user1** and set password
* create directory - **/opt/mongo**
* cp mongodb.tgz /opt/mongo
* cd /opt/mongo
* tar -xvf mongodb.tgz
* cd .. -> bin folder should be there
* mark the new user for these file **chown -R**

### Command
1. **use** - use db_name //created new database and current database
```
use newDb //create new db or switched to newDb
```

2. **db** - return current selected db

3. db.dropDatabase()
```
db.dropDatabase() - drop current database
```

4. show databases - show list of all databases

5. show collections - show list of collections in selected databases

6. db.players.insert({"name": "ranjan"}) - insert item in to collection 
```
db.players.insert({"name": "ranjan"})
or
db.players.insert([{"name": "ranjan"}, {"name": "Gopal"}, {"name": "Shyam"}])
```
7. db.players.find() - list down all the items in collection
```
db.players.find()
```

8. db.players.find().pretty() - pretty formatted

9. db.players.findOne() - find first element from collection

10. db.players.remove({"_id" : ObjectId("59305f3385cdf90196d56481")}) - remove document with this id

11. db.players.remove({"_id" : ObjectId("59305f3385cdf90196d56481")}, {"name":"Gautam"})

12. db.players.drop() - drop collection
 
13. db.players.find({"name": "ranjan"}) - return document with name ranjan
```
//matching both the criteria - this is and cretria
db.players.find(
  {
    "name": "ranjan", 
    "age": 28
  }
)

//or criteria
db.players.find(
  {
    $or: [
      {"position": "Left Wing"},
      {"position": "Right Wing"}
    ]
  }
)

//greater than or less that - $gt, $gte, $lt, $lte, $ne
db.players.find(
  { "age" : {$gt: 30}}
)

//field what i want to return set to 1, and 0 for not to be return
db.players.find(
  { "age" : {$gt: 30}},
  { "name": 1, "_id": 0 } //_id by default getting returned so explicitly tell not to be return
)

//use limit() - to reutrn required number of result 
db.players.find(
  { "age" : {$gt: 30}}
).limit(3)  //first 3 document

//use skip() - to reutrn required number of result and skip some document
db.players.find(
  { "age" : {$gt: 30}}
).skip(2)  //skip first 2 document
 
```

14. db.players.findOne({"name": "ranjan"}) - find first document with name ranjan

15. db.players.find().count() - returns number of documents returned

## Indexing
* Information about query - explain("executionStats") - extra information about your query
```
db.players.find(
  { "age" : {$gt: 30}}
).explain("executionStats")
-> This will return the executionStats details -> which tells, suppose there are 100 documents in this collection -> totalDocExamined - 100
```

* Create Index for age - 
```
db.users.ensureIndex({"age": 1}) -> return numIndexesBefore - 1, this refers _id and numIndexAfter - 2, this refers age and _id indexes
```

* we can check all indexes - 
```
db.users.getIndexes() - return all indexes for a collection
```

* now when you check executionStats with indexed collection
```
db.players.find(
  { "age" : {$gt: 30}}
).explain("executionStats")
-> This will return the executionStats details -> which tells, suppose there are 100 documents in this collection -> totalDocExamined - 2
-> It's not examined all document
```

* you can also drop the indexes
```
db.users.dropIndex({"age": 1})
```

### Aggregation & Groups
* how many users have blue eyes, green eyes, grey eyes - basically based on eye color
```
db.users.aggregate(
  {
    $group: {
      _id: "$eyeColor",
      total: {$sum: 1}
    }
  }
)
```

* how many users having male / female gender - $sum
```
db.users.aggregate(
  {
    $group: {
      _id: "$gender",
      total: {$sum: 1}
    }
  }
)
```

* Average age of male and female user - $avg
```
db.users.aggregate(
  {
    $group: {
      _id: "$gender",
      avgAge: {$avg: "$age"}
    }
  }
)
```
* similar functions - $max, $min
* find richest male and female
```
db.users.aggregate(
  {
    $group: {
      _id: "$gender",
      max_assets: {$max: "$balance"}
    }
  }
)

//similarly for min
db.users.aggregate(
  {
    $group: {
      _id: "$gender",
      min_assets: {$min: "$balance"}
    }
  }
)
```