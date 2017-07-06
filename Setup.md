# ClassDB Setup
This document explains how to install and configure ClassDB in an existing PostgreSQL (Postgres) instance. It also details each ClassDB component and explains how to install them. For the install guide only, skip to the "Component Installation" section.

## Prerequisites
ClassDB requires an existing instance of Postgres to run on. This documentation does not go into detail on how to install and configure a Posrtgres instance, however it details some requirements for ClassDB to function correctly. ClassDB has been primarily tested with the [BigSQL Postgres 9.6.3 distribution](https://www.bigsql.org/) on Windows 10 and Ubuntu Server 16.04.

ClassDB currently requires a "fully owned instance" of Postgres to function correctly. We define "fully owned instance" as one which you have full control over the host server. This includes Postgres instances running on a local machine, a local virtual machine, or a virtual machine instance in a cloud service such as Amazon EC2 or Azure VM. ClassDB does not support platform as a service (PaaS) instances, such as Amazon RDS or Azure Database for PostgreSQL.

Additionally, the Postgres instance must be configured to accept connections from external clients. Depending on the distribution used, the instance may already be pre-configured to accept external connections. For example, the BigSQL distribution accepts connections from authorized database users connecting with remote clients. If the instance is not configured to accept incoming connections, refer to the [Postgres documentation](https://www.postgresql.org/docs/9.6/static/auth-pg-hba-conf.html) on how to allow connections from remote clients.

## Required Components
There are three ClassDB components that are required for ClassDB to function. These components provide the core functionality of ClassDB, including
configuration of user permissions and procedures to create and manage users. In order to install the required components, you must have access to a
superuser account.

### prepareClassServer.sql
- Permissions Required: ```superuser```

```prepareClassServer.sql``` performs server level configuration for ClassDB. It creates the four user roles that are used by ClassDB:

- Instructor
- DBManager
- Student
- ClassDB

These roles are explained in detail in the Application Overview.

### createClassDB.sql !!!REMOVE ME IF WE DECIDE TO OMIT THIS FILE FROM M1!!!
- Permissions Required: ```superuser```

```createClassDB.sql``` creates a seperate database of use by ClassDB. All operations related to ClassDB are isolated to this database. For instance,
all student schemas are stored in this database.

### addHelperFunctions.sql
- Permissions Required: ```superuser```

```addHelperFunctions.sql``` creates several helper functions that are used internally by ClassDB.

### prepareClassDB.sql
- Permissions Required: ```superuser```

```prepareClassDB.sql``` creates all procedures used to manage ClassDB users, and sets up appropriate access controls for each of the
four ClassDB roles.

## Optional Components
There are two optional components provided with ClassDB. These components are not required for the core functionality of ClassDB. Additionally,
they may require extended permissions to install and use.

### metaFunctions.sql
- Permissions Required: None

```metaFunctions.sql``` provides two helper functions intened to be used by students. These functions provide an easy way for a student to list all
tables in a schema, and to get information about all columns in a given table.

### prepareUserLogging.sql
- Permissions Required: ```superuser```

```prepareUserLogging.sql``` provides a set of facilities to log and monitor user activity against the ClassDB database. The first facility provided
is DDL statement logging. This facility stores data about the last DDL statement performed and the total number of DDL statements performed
for each Student user in the ```classdb.student``` table. The second facility is connection logging using the
external Postgres log file. A procedure is provided to analyze the log file, and store the last connection time and total number of connections
for each Student user in ```classdb.student```.

## Example Schema
ClassDB also includes an example schema called ```Shelter```. This schema contains a system for managing adoptions at a fictional animal shelter. It is intended as an example students can refer to. The schema is read-only for Students, while Instructors and DBManagers have read and write access. This example schema is not required, and is only intended as a teaching aid.

### createShelterSchema.sql
- Permissions Required: ```superuser```

This script creates the ```Shelter``` schema. It first creates a separate schema called ```shelter```, then creates the schema tables. It also sets the appropriate permissions for the schema and tables.

### populateShelterSchema.sql
- Permissions Required: Write access to the shelter schema

This script populates the shelter schema with sample data. Any user with write access to the shelter schema can execute this script. By default, that includes all Instructors and DBManagers.

### dropShelter.sql
- Permissions Required: ```superuser```

This script removes the ```shelter``` schema and all objects contained within.

## Recommended Minimum Installation
We recommend that all of the required components, and ```metaFunctions.sql``` are installed at a minimum. ```metaFunctions.sql``` requires
no privileges beyond the required components, and provides useful functionality to students. We would only recommend leaving out ```metaFunctions.sql```
if you specifically do not want students to have access to those functions.

We also recommend installing ```prepareUserLogging.sql``` if you have sufficient privileges. It is not a required component only because
the monitoring facilities require superuser permissions, which might not always be available.

## Component Installation
To install ClassDB, the script for each of the components must be executed. To do this, connect to your Postgres instance using the credentials
of an account that has sufficient permissions to install the desired components. To reiterate, ```superuser```  permissions are required
to install ClassDB. The components installed perform exactly the same, regardless of the account used for installation, as long as that account meets the permissions requirements.

Once your are connected to your instance, the scripts must be run in the following order ([R] denotes required, [O] denotes optional):
1. [R] ```prepareClassServer.sql```
2. [R] ```addHelperFunctions.sql```
3. [R] ```createClassDB.sql```
4. [R] ```prepareClassDB.sql```
5. [O] ```metaFunctions.sql```
6. [O] ```prepareUserLogging.sql```
7. [O] ```createShelter.sql```
8. [O] ```populateShelter.sql```

## Verifying Installation
The following queries can be used to verify that each component has been installed correctly:
1. ```prepareClassServer.sql```: Executing the folloing query should return four rows, once matching each role in the ```WHERE``` clause.
```sql
SELECT * FROM pg_roles
WHERE rolname = 'student'
   OR rolname = 'instructor'
   OR rolname = 'dbmanager'
   OR rolname = 'classdb';
```

2. ```createClassDB.sql```: When connection to your Postgresinstance, you should be able to connect to a databse with the appropriate name.

3. ```prepareClassDB.sql```: Once connected to the ClassDB database, executing the following query should return one row, showing a schema named 'classdb'.
```sql
SELECT *
FROM INFORMATION_SCHEMA.SCHEMATA
WHERE schema_name = 'classdb';
```

4. ```metaFunctions.sql```: While connected to the ClassDB database, you should be able to execute the functions ```public.listTables()``` and
```public.describe()```.

5. ```prepareUserLogging.sql```: While connected to the ClassDB database, you should be able to execute the function ```classdb.importLog()```.
Additionally, the following query should return two rows.
```sql
SELECT *
FROM pg_event_trigger
WHERE evtname = 'updatestudentactivitytriggerdrop'
   OR evtname = 'updatestudentactivitytriggerddl';
```
---
Setup.md - ClassDB Documentation

Steven Rollo
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.  
Licensed to others under CC 4.0 BY-SA-NC: https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.
