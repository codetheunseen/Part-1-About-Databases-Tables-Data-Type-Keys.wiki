## Welcome to the Part-1-About-Databases-Tables-Data-Type-Keys!

🚀 Ready to kickstart your journey to becoming a Data Scientist, Data Engineer, or Business/Data Analyst? We’ve got your back every step of the way! 

🌟 Below, you’ll find everything you need to start mastering SQL – from basic CRUD operations to more advanced concepts coming soon!!.

💡 Pro Tip: Don’t just read through the syntax, get your hands dirty! Change the data, experiment with creating different databases and tables to truly learn and reinforce your skills.

[Notes - All about Database, Table, Data Type & Keys.pdf](https://github.com/user-attachments/files/18480650/Notes.-.All.about.Database.Table.Data.Type.Keys.pdf)

Find the syntax for CRUD. It is recommended that you must change the data and try creating different database and table.

Here’s your starting point:

_Syntax to create database_
```sql
CREATE DATABASE EMPLOYEE_INFO;
```

_Syntax to use database_
```sql
USE EMPLOYEE_INFO;
```

_Syntax to create table_
```sql
CREATE TABLE EMPLOYEE_DETAILS
(ID INT PRIMARY KEY,
EMPLOYEE_NAME VARCHAR(255) NOT NULL,
GENDER  VARCHAR(255));
```

_Syntax to Insert Data into table_
```sql
INSERT INTO EMPLOYEE_DETAILS( ID, EMPLOYEE_NAME, GENDER) 
VALUES (1, 'June',''),
(2, 'Alice','Male'),
(3,'Bob','Male');
```

_Syntax to Read all the columns from table_
```sql
SELECT * FROM EMPLOYEE_DETAILS;
```

_Syntax to Update table_
```sql
UPDATE EMPLOYEE_DETAILS 
SET GENDER = 'Female' 
where id = 1
```

_Syntax to Drop Database_
```sql
DROP TABLE EMPLOYEE_DETAILS;
```

_Syntax to Drop Database_
```sql
DROP DATABASE EMPLOYEE_INFO;
```
---

## Understand about all the Data types
[Data Types.pdf](https://github.com/user-attachments/files/18480811/Data.Types.pdf)

