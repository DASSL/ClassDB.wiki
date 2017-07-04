# User Logging
The ClassDB user logging system, created with ```prepareUserLogging.sql```, records the level of activity of each student user. Two specific metrics are recorded, DDL statements executed, and connections made to the DBMS. This document will demonstrate how to work with both logging components.

## DDL Statement Logging
ClassDB contains two event triggers that automatically execute a function when a DDL statement is executed. This function modifies four columns in the ```classdb.student``` table. The following table gives an overview of each column:

| Column | Type | Description |
| ------ | ---- | ----------- |
| lastDDLActivity | TIMESTAMP | Timestamp (in UTC) of the last DDL statement the student executed |
| lastDDLOperation | VARCHAR(64) | Tag of the last DDL statement executed, for example ```CREATE TABLE``` |
| lastDDLObject | VARCHAR(256) | Name of the object modified by the last DDL statement executed |
| DDLCount | INT | The total number of DDL statments executed |

## Connection Logging
Unlike DDL statement logging, connection logging is not fully automated. While each connection to the DBMS is automatically recorded in Postgres' log file, ```classdb.importLog()``` must be manually executed to update the ```classdb.student table```

There are two columns in the student table for connection logging, summarized in the following table:

| Column | Type | Description |
| ------ | ---- | ----------- |
| lastConnection | TIMESTAMP | Timestamp (in UTC) of the last connection made to the DBMS |
| connectionCount | INT | The total number of connections made to the DBMS. Note that since many clients establish multiple connections per session, this number is usually higher than the actual number of times a studnet has used the DBMS |

## Importing the Connection Logs
Any Instructor or DBManager has permissions to import the connection logs. To import the connection logs and update the student table, simple execute:
```sql
SELECT classdb.importLog();
```
The procedure is slightly different the first time you import the logs. ```classdb.importLog()``` relies on dates in the student table to figure out which files to import, however if no Student has previously connected, this information is not present. The function accepts an optional ```DATE``` parameter for this situation. When supplied, all logs between the given date and current date will be imported. Again, this is only necessary if no student has a lastConnection date. If the following query returns NULL, it confirms that no student has a connection recorded:
```sql
SELECT MAX(lastConnection)
FROM classdb.student;
```

---
User-Logging.md - ClassDB Documentation

Steven Rollo
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.  
Licensed to others under CC 4.0 BY-SA-NC: https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.
