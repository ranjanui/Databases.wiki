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

