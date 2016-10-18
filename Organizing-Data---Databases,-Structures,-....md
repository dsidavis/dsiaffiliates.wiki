The topic for the next group meeting is organizing data. We'll discuss practical aspects of organizing data
using databases, data structures, etc. Please read about these and add to this page 
* links, 
* questions, 
* examples of problematic data you are working with here,
* ...


Different relational database engines include
* MySQL
* SQLite
* PostgreSQL
* Oracle
* Microsoft Access
* Hive (used in Hadoop)

Recently, there has been a lot of interest in non-relational databases, often called NoSQL databases. 
These are also sometimes called document stores.  The schema for the data are often a lot less structured and regular.
See http://nosql-database.org/. These include
* MongoDB
* HBase (used in Hadoop)
* Cassandra
* Amazon SimpleDB
* Graph databases

Column oriented databases are slightly different and include MonetDB.

# Relational Databases

Relational databases use tables to store information, as opposed to flat files (like .csvs). The standard fields and records are represented as columns (fields) and rows (records) in a table.

From [How Stuff Works' article on relational databases:](http://computer.howstuffworks.com/question599.htm)
> Relational databases are created using a special computer language, structured query language (SQL), that is the standard for database interoperability. SQL is the foundation for all of the popular database applications available today, from Access to Oracle.