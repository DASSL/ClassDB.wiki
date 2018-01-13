[ClassDB Home](Home) \| [Table of Contents](Table-of-Contents)

---
# Scripts

_Author: Steven Rollo_

This documents the scripts included in ClassDB. A description of each script, what permissions it requires, and when to use it are provided. The directory structure of the ClassDB repository is also provided.

## Directory Structure
The `src` folder is organized in a hierarchy designed to clarify the usage of each ClassDB script. There are two top level directories:

| Name | Description |
| ---- | ----------- |
| `db` | The scripts in this folder contain the database-level components of ClassDB. They must be run once per database. |  
| `server` | The scripts in this folder contain the server-level components of ClassDB. They only need to be ran once per server. |

Each of these directories contains up to three sub-directories. Additionally, each contains the uninstall script for components located in the sub-directories.

| Name | Description |
| ---- | ----------- |
| `core` | These scripts install components that are required for ClassDB to function |
| `opt` | These scripts install components that are useful, but are not necessary to use ClassDB to its full potential |
| `reco` | These scripts install components that significantly increase the utility of ClassDB, but are not necessary for ClassDB to function |


## Core Scripts
There are seven ClassDB scripts that are required for ClassDB to function. These scripts install the core functionality of ClassDB, including configuration of user permissions and procedures to create and manage users. In order to install the required components, you must have access to a superuser account. Two additional scripts are provided to install all of the server and database level components, respectively.

### prepareServerCore.sql
- Level: Server
- Permissions Required: `superuser`

`prepareServerCore.sql` performs server level configuration for ClassDB, and should be run once per Postgres instance. It creates the four user roles that are used by ClassDB:

- `classdb_instructor`
- `classdb_student`
- `classdb_dbmanager`
- `classdb`

These roles are explained in detail in the [Roles overview](Roles).

### initializeDBCore.sql
- Level: Database
- Permissions Required: `superuser`

`initializeDBCore.sql` sets appropriate permissions for each ClassDB role on the current database, and creates the ClassDB schema.

### addHelpersCore.sql
- Level: Database
- Permissions Required: `superuser`

`addHelpers.sql` creates several helper functions that are used internally by ClassDB.

### addRoleBaseMgmtCore.sql
- Level: Database
- Permissions Required: `superuser`

`addRoleBaseMgmtCore.sql` creates the base ClassDB role system, which all other ClassDB roles are based on.

### addClassDBRolesMgmtCore.sql
- Level: Database
- Permissions Required: `superuser`

`addClassDBRolesMgmtCore.sql` creates functions for managing ClassDB users.

### addUserMgmtCore.sql
- Level: Database
- Permissions Required: `superuser`

`addUserMgmtCore.sql` creates tables for logging information about ClassDB users.

### initializeDBCore.psql
- Level: Database
- Permissions Required: `superuser`

'initializeDBCore.psql' is a helper script that runs all of the core database-level installation scripts at once. It uses psql meta-commands to do this, so it must be run using psql. The `.psql` file extension was added to help distinguish it from normal sql scripts.

## Optional Scripts
There are four optional components provided with ClassDB. These scripts provide useful additions, but are not required for the core functionality of ClassDB.

### addCatalogMgmt.sql
- Permissions Required: None

`addCatalogMgmt.sql` provides two helper functions intended to be used by students. These functions provide an easy way for a student to list all tables in a schema, and to get information about all columns in a given table. It should be run once per database.

### addDDLMonitors.sql
- Permissions Required: `superuser`

`addDDLMonitors.sql` provides the DDL statement logging for Student users. This facility stores information about the last DDL statement performed and the total number of DDL statements performed by each Student user in the `classdb.student` table. It should be run once per database.

### enableServerLogging.sql
- Permissions Required: `superuser`

`enableServerLogging.sql` modifies the Postgres logging system configuration. These changes cause Postgres to log connections made to the DBMS. It should be run once per Postgres instance.

### addLogMgmt.sql
- Permissions Required: `superuser`

`addLogMgmt.sql` provides connection logging using the external Postgres log file. A procedure is provided to analyze the log file, and store the last connection time and total number of connections for each Student user in `classdb.student`.
It should be run once per database.

## Example Schema
ClassDB also includes an example schema called `Shelter`. This schema contains a system for managing adoptions at a fictional animal shelter. It is intended as an example students can refer to. The schema is read-only for Students, while Instructors and DBManagers have read and write access. This example schema is not required, and is only intended as a teaching aid.

### createShelterSchema.sql
- Permissions Required: `superuser`

This script creates the `Shelter` schema. It first creates a separate schema called `shelter`, then creates the schema tables. It also sets the appropriate permissions for the schema and tables. It should be run once per database

### populateShelterSchema.sql
- Permissions Required: Write access to the shelter schema

This script populates the shelter schema with sample data. Any user with write access to the shelter schema can execute this script. By default, that includes all Instructors and DBManagers. It should be run once per database.

### dropShelterSchema.sql
- Permissions Required: `superuser`

This script removes the `shelter` schema and all objects contained within. It should be run once per database.

## Uninstall Scripts
The following scripts are used to remove ClassDB components from a database or instance.

### removeFromDB.sql

`removeFromDB.sql` removes all ClassDB database level components from a single database. This includes the ClassDB schema and all contained objects, the catalog management functions, and the DDL monitoring triggers. It also preserves all user schemas by changing their owner from ClassDB to the appropriate user.

### removeFromServer.sql

`removeFromServer.sql` removes all ClassDB server level components. This includes all the ClassDB roles. `removeFromDB.sql` must be run on all database ClassDB is installed on before `removeFromServer.sql` can be used.

---
