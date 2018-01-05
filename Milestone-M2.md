This page lists the goals and tasks for ClassDB Milestone M2. Tasks completed in this milestone contribute to release/version 1.1.0.

The focus is on fixing issues and making sure the documentation is updated as issues are fixed and features are added. That is, **no code changes without corresponding changes to documentation**.

The tasks are designed to make it easier for instructors to track/understand student activity, as well as to make it easier for students to examine their own activity.

Please add tasks to lists in appropriate section. If a list or a section does not exist, add it. Choose a task to work on and write your last name at the end of the task text in bold. When the task is complete, place a check mark the task's list item.

## Issues
- [ ] Address issues marked for this milestone (no need to re-list issues here)

## Features

**User and team management: Database**

- [x] [Design outline (both data and functions)](https://github.com/DASSL/ClassDB/wiki/User-and-Team-Management-(M2)) --**Murthy** 
- [ ] ER Schema -- **Kelly**
- [ ] Physical design
  - [x] Table RoleBase --**Murthy**
  - [ ] Tables `DDLActivity` and `ConnectionActivity` --**Murthy**
  - [ ] View `User`
  - [ ] Views `Instructor`, `Student`, and `DBManager`

**User and team management: Functions**

- [ ] addRoleBaseMgmt.sql -- **Murthy**
  - [ ] `createRole(roleName, fullName, isTeam, schemaName, extraInfo, okIfRoleExists, okIfSchemaExists, initialPwd)`
  - [ ] `revokeClassDBRole(userName, classdbRoleName)`
    - Applies only to users; not to teams
    - Only revokes role membership from one of the three ClassDB roles: instructor, student, dbmanager
    - Does **not** drop role, because dropping requires additional choices (see function `dropRole`)
  - [ ] `dropRole(roleName, schemaDisposition, newSchemaOwnerName)`
    - Drops role and deletes corresponding row from `RoleBase`
    - `schemaDisposition` says what to do with role's schema: `drop`, `drop cascade`, `reassignToClassDBInstructor`, `reassignToClassDBStudent`, `reassignToClassDBManager`, `reassignToAnotherRole`,
    - `newSchemaOwnerName` is the name of the server role the schema is assigned to: used only if `schemaDisposition` is `reassignToAnotherRole`

**Instructor/Student/DBManager management** 
- Functions shown only for student management
- [ ] `createStudent(userName, fullName, extraInfo, okIfRoleExists, okIfSchemaExists, initialPwd)` -- **Figueroa**
  - Calls `createRole` and then does student-specific things
- [ ] `revokeStudent(userName)`
  - Calls `revokeRole` and then does student-specific things
- [ ] `dropStudent(userName, schemaDisposition, newSchemaOwnerName)`
  - Calls `dropRole` and then does student-specific things
- [ ] `dropAllStudents(schemaDisposition, newSchemaOwnerName)`
  - Calls `dropStudent` for all known students
- [ ] Similar functions for instructors  
- [ ] Similar functions for DB managers  

**Additional Functions** - **Rollo**
- These are defined first for referential integrity
- [ ] ClassDB.getUserActivitySummary(UserName)
    - Proposed new function for getting an activity summary for a single supplied user
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`
    - Columns:
        - `DDLCount`, `LastDDLObject`, `LastDDLActivityAtUTC`, `ConnectionCount`, `LastConnectionAtUTC` from `ClassDB.User`
- [ ] Public.getMyActivitySummary()
    - Proposed new name for `Public.MyActivity()`. Queries `ClassDB.getUserActivitySummary` for the session user only
    - The new names leave room for functions / views that display the entire DDL and connection activity logs for each user
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`, `ClassDB_Student`
    - Queries: `ClassDB.getUserActivitySummary(session_user)`
    - Columns:
        - All from `ClassDB.getUserActivitySummary(session_user)`

**Additional Views** - **Rollo**
- [ ] ClassDB.StudentActivityAll
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`
    - Columns:
        - `UserName`, `LastDDLActivityAtUTC`, `LastDDLOperation`, `LastDDLObject`, `DDLCount`, `LastConnectionAtUTC`,`ConnectionCount` from `ClassDB.User`
- [ ] ClassDB.StudentActivityAnon
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.StudentActivityAll`
    - Columns: All from `ClassDB.StudentActivityAll` except `UserName`
- [ ] Public.MyActivitySummary
    - Proposed new name for `Public.MyActivity`
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`, `ClassDB_Student`
    - Queries: `ClassDB.getMyActivitySummary`
    - Columns: All from `Public.getMyActivitySummary()`
- [ ] ClassDB.StudentTable
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`, `INFORMATION_SCHEMA.Tables`
    - Columns:
        - `UserName`: `Table_Schema` from `INFORMATION_SCHEMA.Tables`
        - `TableName`: `Table_Name` from `INFORMATION_SCHEMA.Tables`
        - `TableType`: `Table_Type` from `INFORMATION_SCHEMA.Tables`
- [ ] ClassDB.StudentTableCount
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`, `INFORMATION_SCHEMA.Tables`
    - Columns:
        - `UserName`: `Table_Schema` from `INFORMATION_SCHEMA.Tables`
        - `TableCount`: `COUNT(*)` of result

## Documentation

- [ ] Criteria for when an object is a function vs. a view [(link to wip page)](https://github.com/DASSL/ClassDB/wiki/Function-Versus-View-%5BObject-Criteria%5D-(M2))
- [ ] Criteria for when an object is placed in the classdb schema vs. the public schema [(link to wip page)](https://github.com/DASSL/ClassDB/wiki/ClassDB-Schema-Versus-Public-Schema-%5BObject-Criteria%5D-(M2))
- [ ] Describe procedure for upgrading from version 1.0 of ClassDB to version 1.1.

## Version upgrade

- [ ] Create script to port existing data over from version 1.0 of ClassDB to version 1.1
  - Alternatively, create "patch" script to upgrade an existing instance of v1.0 to v1.1
  - A list of changes that need to be made during an upgrade is maintained [here](https://github.com/DASSL/ClassDB/wiki/M1-to-M2-Installation-Updgrade-Changes)

## Postgres 10

- [ ] Perform a trial-run of ClassDB on most recent release of PostgreSQL ([10.1](https://www.postgresql.org/docs/10/static/release-10-1.html) as of 12/26/17).
  - [ ] Test current installation procedure
  - [ ] Run and verify unit tests
  - [ ] Run and verify privilege tests
  - [ ] Import test roster located in `ClassDB/tests/importStudents`
  - [ ] Perform full system test which involves adding artificial activity and verifying all functionality of ClassDB
    - No integration or system tests have been defined for ClassDB - this last step may involve the creation of these tests, or at the very least, precisely documenting what steps have been taken and with what data, to the point that they can then be repeated by other contributors. Working through the ClassDB documentation may be helpful in this task. Possible examples of activity may include:
    - CRUD operations by Student, DBManager, and Instructor roles
    - Importing and reading user activity
    - Testing connection management
    - Testing statement timeouts and connection limits
    - ...and so on
- [ ] Update production server to most recent tested release of Postgres.
- [ ] Investigate any new features introduced with version 10 for possible current and future use.
