# Monitoring User Activity in PostgreSQL
***
## Overview
In a classroom setting, it is important for instructors to have tools to monitor student understanding and participation.  Since students will be
using a single DBMS instance with ClassDB, we have to opritunity to log data related to their usage of the system.  This data can help the instructor
better understand how student performance relates to their usage of the system.  We selected two specific metrics to monitor, connections and
DDL statements.  The combination of these metrics can show an instructor both how often a student uses the system, and how active a student is once 
connected.
  
## 1. Selecting Activities to Monitor
We selected connection and DDL statement logging based on the the amount of detail into student activites, capabilities of PostgreSQL, and the amount of
data required for logging.  Connection logging is cetainly a necessary metric to monitor student usage of ClassDB.  We decided to record both the
last connection timestamp and number of connections made by each student.  This allows the instructor to see generally when a student has used the
system, and how often.  We also decided not to keep a log of each individual connection to the system, since the amount of data needed could grown very
quickly with a large number of students using the system.

We also decided to monitor DDL statements.  By recording the number of DDL statements executed and timestamp of the last DDL command executed
for each student, the instructor can monitor how much activity each student performs when using the system.  While Postgres has the ability to log
all queries executed on the system, this generates a large amount of data very quickly.  DDL statement logging can be easily implemented using
a trigger, and the amount of data storage required can be reduced by only storing the last timestamp and total number of statements.

## 2. Connection Logging
While other DBMSs implement a logon trigger to help log connection information inside the DBMS, Postgres provides no direct method to log 
connection information inside the DBMS.  The system view ```pg_stat_activity``` provdies a way to view current connections inside the DBMS, however 
there is no way to create a log of the information in this view [1].  Postgres, however, supports connection logging to an external log file [2].
Additionally, there is a facility to copy information in a log file into a table inside the DBMS.  Using this, we were able to implement a function
to update the last connection timestamp for users, and the number of total connections.

This method has some drawbacks, however.  Perhaps most glaringly, this method cannot update the connection information in real time.  A function
must be run to update user connection statistics.  Additionally, this method depends on the server logs, so they must be configured to have
predictable filenames that can be accessed by the updater function.

### 2.1 Server Configuration
Several server settings must be changed to support connection logging.  Figure 1 shows the ```ALTER SYSTEM``` commands that can be executed to enable
the correct settings.  ```log_connections``` must be set to 'on' for the server to record connections to the logs.  

```sql
ALTER SYSTEM SET log_connections TO 'on';
ALTER SYSTEM SET log_destination TO 'csvlog';
ALTER SYSTEM SET log_filename TO 'postgresql-%d.log';
```
###### Figure 1. Server configuration settings required for connection logging 
***

```log_destination``` set to 'csvlog' causes lines to be written to the log in a csv format, an example is shown in figure 2.  This is required 
for the log import process [1].  Additionally, we set ```log_filename``` to a simple patteren.  '%d' denotes the current day number.  
This also causes the daily log rotation to overwrite old log files monthly.

```
2017-06-15 16:23:23.510 EDT,"postgres","postgres",5316,"127.0.0.1:49409",5942ecbb.14c4,2,"",2017-06-15 16:23:23 EDT,6/4816,0,LOG,00000,"connection authorized: user=postgres database=postgres",,,,,,,,,""
```
###### Figure 2. Example server log line with 'csvlog' enabled
***

### 2.2 Importing Server Logs
Postgres provides a special form of the ```COPY...FROM``` statement for importing log files.  The documentation states that the table schema shown in
figure 3 is required for the table that will be the targer of the import.
```sql
CREATE TABLE classdb.postgresLog
(
   log_time TIMESTAMP(3) WITH TIME ZONE,
   user_name TEXT,
   database_name TEXT,
   process_id INTEGER,
   connection_from TEXT,
   session_id TEXT,
   session_line_num BIGINT,
   command_tag TEXT,
   session_start_time TIMESTAMP WITH TIME ZONE,
   virtual_transaction_id TEXT,
   transaction_id BIGINT,
   error_severity TEXT,
   sql_state_code TEXT,
   message TEXT,
   detail TEXT,
   hint TEXT,
   internal_query TEXT,
   internal_query_pos INTEGER,
   context TEXT,
   query TEXT,
   query_pos INTEGER,
   location TEXT,
   application_name TEXT,
   PRIMARY KEY (session_id, session_line_num)   
);
```
###### Figure 3. Table schema to temporarily hold log data
***

Figure 4 shows the function ClassDB uses to both import the logs and update the connection statistics for each user.  First, the function assembles the
full path of the log file using the ```log_directory``` system setting and an expression matching our log file naming pattern.  Next, the ```COPY```
statement is executed, which copies each line in the log file to a row in ```classdb.postgresLog```.  Then, an ```UPDATE``` is performed on the
student table, updating their connection statistics based on lines found in the log file.  Finally, all rows in ```classdb.postgresLog``` are removed,
since we only needed them to update the student table.

```sql
CREATE OR REPLACE FUNCTION classdb.importLog(INT) 
RETURNS VOID AS
$$
DECLARE
   logPath TEXT;
BEGIN 
   logPath := (SELECT setting FROM pg_settings WHERE "name" = 'log_directory') || '/postgresql-' || $1 || '.csv';
   EXECUTE format('COPY classdb.postgresLog FROM ''%s'' WITH csv', logPath);

   UPDATE classdb.student 
   SET lastConnection = (pg.log_time AT TIME ZONE 'utc'),
   connectionCount = connectionCount + 1
   FROM classdb.postgresLog pg
   WHERE userName = pg.user_name;

   TRUNCATE classdb.postgresLog;
END;
$$ LANGUAGE plpgsql;
```
###### Figure 4. Function to import log data and update the connection log
***

## 3. DDL Statement Logging

```sql
CREATE OR REPLACE FUNCTION classdb.updateStudentActivity() 
RETURNS event_trigger AS
$$
DECLARE
   objId TEXT;
BEGIN
    IF TG_EVENT = 'ddl_command_end' THEN
      SELECT object_identity 
      FROM pg_event_trigger_ddl_commands()
      WHERE object_identity IS NOT NULL
      ORDER BY object_identity LIMIT 1 
      INTO objId;
   ELSIF TG_EVENT = 'sql_drop' THEN
      SELECT object_identity
      FROM pg_event_trigger_dropped_objects() 
      WHERE object_identity IS NOT NULL
      ORDER BY object_identity LIMIT 1
      INTO objId;
   END IF;

   IF objId IS NOT NULL THEN 
      UPDATE classdb.Student
      SET lastDDLActivity = (SELECT current_timestamp AT TIME ZONE 'utc'),
      DDLCount = DDLCount + 1,
      lastDDLOperation = TG_TAG,
      lastDDLObject = objId
      WHERE userName = session_user;
   END IF;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER;
```
###### Figure 5. Function used to update the student statistics when a DDL event is triggered
***

```sql
CREATE EVENT TRIGGER updateStudentActivityTriggerDrop
ON sql_drop
EXECUTE PROCEDURE classdb.updateStudentActivity();

CREATE EVENT TRIGGER updateStudentActivityTriggerDDL
ON ddl_command_end
EXECUTE PROCEDURE classdb.updateStudentActivity();
```
###### Figure 6. Event trigger definitions to capture DDL events
***

## 4. Limitations and Considerations

## 5. Summary

***
### References:
1. [Official Postgres Documentation (Statistics Collector)](https://www.postgresql.org/docs/9.6/static/monitoring-stats.html)
2. [Official Postgres Documentation (Logging Configuration)](https://www.postgresql.org/docs/9.6/static/runtime-config-logging.html)

