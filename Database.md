## Database category
* 3 categories of databases:
  1. RDBMS/OLTP/Real Time - Relational Database Management System, Online Transactional Processing System - Oracle, MySql, MS SQL, DB2 etc
  2. OLAP/DSS/DW - Online Analytical Processing/Decision Support System/ Datawarehouse - Netezza, SA Hana, Oracle Express, Teradata etc 
  3. NoSQL/NewSql/Bigdata - MongoDB, HBase, Cassandra, CouchDB etc

## OLTP
* online sales app, ATM transaction, retail transaction - real time 
* what if want some reporting/analysis on these DB(BI Reporting) - may slow down performance

## OLAP Database
* ETL - Extraction Transformation Load - using which we can perform BI reporting with OLTP database
* migrate data to some centralize location in batch - perform BI reporting on some interval
* products are Netezza, SAP Hana, Oracle Express etc
* Tools are Quick View, Tablue, Pentaho, Jaspersoft with OLTP

## NoSQL
* Having capability of both transnational as well as Reporting

## Challenges with Relational Database
### Data Types and OOP
* Unstructured data
* semi-structured data
* polymorphic data

### Volume of data
* Petabytes of data
* Trillions of records
* Millions of queries per seconds

### Agile Development
* Iterative
* Short development cycle
* new workload

### New Architecture
* Horizontal scaling
* Commodity servers
* Cloud computing

## Benefits of MongoDB
* Hierarchical data structure
* Dynamic schema
* Native OOP Language
* Scale
* Performance
* Software cost
* data consistency
* Ease of use

## What is NoSQL
* Next Gen databases
* Distributed architecture
* Non-Relational
* Open source
* Horizontal Scalable
* Schema-Less
* Can manage huge amount of data

## Why NoSQL
* nature of data
* unstructured data
* application development agility

## Types of NoSQL Databases
* There are categories:  
1. Key value - Simplest NoSQL database, data store as key value pair - Mem cached, Redis
2. Columnar - columns of data to be store instead of rows - Cassandra, Hbase, Bigtable
3. **Document Base** - Each key with a complex data structure - document - MongoDB, CouchDB
4. Graph Store - store data about network such as network connection - Neo4J, Oracle NoSQL

## Consistency
* SQL - Follow ACID Property
* NoSQL - Follows BASE Property

### ACID (Atomic-Consistent-Isolated-Durable)
* Atomic - Transaction - logical unit - work either completed or none of completed
* Consistent - after end of transaction - data must be left in consistent state
* Isolated - Modification of data in a transaction must be independent from other transaction
* Durable - after transaction effect must be permanent to system

### BASE - giving up consistency
* Basically Available - 
* Soft State
* Eventually Consistency

## CAP Theorem
* For distributed system
* CAP Theorem states that, there are 3 basic requirement which exist in a special relation when designing application for distributed architecture.
1. Consistency
2. Availability
3. Partition Tolerance

## Before Selection and implementation of NoSQL
* step 1 - right data model
* step 2 - Pros and cons of consistency
* step 3 - Compromise features of RDBMS




