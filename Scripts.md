# Scripts
This documents the scripts included in ClassDB.  A description of each script, what permissions it requires, and when to use it are provided.

## Required Components
There are three ClassDB components that are required for ClassDB to function. These components provide the core functionality of ClassDB, including
configuration of user permissions and procedures to create and manage users. In order to install the required components, you must have access to a superuser account.  

## prepareClassServer.sql
- Permissions Required: ```superuser```

```prepareClassServer.sql``` performs server level configuration for ClassDB. It creates the four user roles that are used by ClassDB:

- Instructor
- DBManager
- Student
- ClassDB

These roles are explained in detail in the Application Overview.

## ~~createClassDB.sql~~
- ~~Permissions Required: ```superuser```~~

~~```createClassDB.sql``` creates a seperate database of use by ClassDB. All operations related to ClassDB are isolated to this database. For instance,
all student schemas are stored in this database.~~

_Remove if file is omitted from M1_

## addHelperFunctions.sql
- Permissions Required: ```superuser```

```addHelperFunctions.sql``` creates several helper functions that are used internally by ClassDB.

## prepareClassDB.sql
- Permissions Required: ```superuser```

```prepareClassDB.sql``` creates all procedures used to manage ClassDB users, and sets up appropriate access controls for each of the
four ClassDB roles.

## Optional Components
There are two optional components provided with ClassDB. These components are not required for the core functionality of ClassDB. Additionally, they may require superuser permissions to install and use.

## metaFunctions.sql
- Permissions Required: None

```metaFunctions.sql``` provides two helper functions intened to be used by students. These functions provide an easy way for a student to list all
tables in a schema, and to get information about all columns in a given table.

## prepareUserLogging.sql
- Permissions Required: ```superuser```

```prepareUserLogging.sql``` provides a set of facilities to log and monitor user activity against the ClassDB database. The first facility provided
is DDL statement logging. This facility stores data about the last DDL statement performed and the total number of DDL statements performed
for each Student user in the ```classdb.student``` table. The second facility is connection logging using the
external Postgres log file. A procedure is provided to analyze the log file, and store the last connection time and total number of connections
for each Student user in ```classdb.student```.

## Example Schema
ClassDB also includes an example schema called ```Shelter```. This schema contains a system for managing adoptions at a fictional animal shelter. It is intended as an example students can refer to. The schema is read-only for Students, while Instructors and DBManagers have read and write access. This example schema is not required, and is only intended as a teaching aid.

## createShelterSchema.sql
- Permissions Required: ```superuser```

This script creates the ```Shelter``` schema. It first creates a separate schema called ```shelter```, then creates the schema tables. It also sets the appropriate permissions for the schema and tables.

## populateShelterSchema.sql
- Permissions Required: Write access to the shelter schema

This script populates the shelter schema with sample data. Any user with write access to the shelter schema can execute this script. By default, that includes all Instructors and DBManagers.

## dropShelterSchema.sql
- Permissions Required: ```superuser```

This script removes the ```shelter``` schema and all objects contained within.