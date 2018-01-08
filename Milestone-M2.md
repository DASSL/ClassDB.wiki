This page lists the goals and tasks for ClassDB Milestone M2. Tasks completed in this milestone contribute to release/version 1.1.0.

The focus is on fixing issues and making sure the documentation is updated as issues are fixed and features are added. That is, **no code changes without corresponding changes to documentation**.

The tasks are designed to make it easier for instructors to track/understand student activity, as well as to make it easier for students to examine their own activity.

Please add tasks to lists in appropriate section. If a list or a section does not exist, add it. Choose a task to work on and write your last name at the end of the task text in bold. When the task is complete, place a check mark the task's list item.

## Issues
- [ ] Address issues marked for this milestone (no need to re-list issues here)

## User and team management

**Design**

- [x] [Design outline](https://github.com/DASSL/ClassDB/wiki/User-and-Team-Management-(M2)) --**Murthy** 

**Database**

- [ ] ER Schema -- **Kelly**
- [ ] `addRoleBaseMgmt.sql`
  - [x] Table `RoleBase` --**Murthy**
- [ ] `addUserMgmt.sql`
  - [ ] Tables `DDLActivity` and `ConnectionActivity` --**Murthy**
  - [ ] View `User` -- **Kelly**
- [ ] `addClassDBRolesMgmt.sql` -- **Figueroa**
  - [ ] Views `Instructor`, `Student`, and `DBManager`

**Core Functions**

- [ ] `addRoleBaseMgmt.sql` -- **Murthy**
  - [x] `createRole`
  - [x] `revokeClassDBRole`
  - [x] `dropRole`

**GroupRole-specific Functions** 
- [ ] `addClassDBRolesMgmt.sql` -- **Figueroa**
  - [ ] Functions for students  
  - [ ] Functions for instructors  
  - [ ] Functions for DB managers  

**Other Functions** 
- [ ] `addLogMgmt.sql` --**Rollo**
  - [ ] `importLog`
  - [ ] DDL logging trigger
- [ ] Prohibit `DROP SCHEMA` with DDL trigger

## Views and View-like Functions -- **Rollo**
[Full sepcifications](https://github.com/DASSL/ClassDB/wiki/Views-and-View-like-Functions-(M2))
- [ ] Functions
    - [x] ClassDB.getUserActivitySummary(UserName)
    - [x] Public.getMyActivitySummary()
    - [ ] ClassDB.getUserDDLActivity(UserName)
    - [ ] Public.getMyDDLActivity()
    - [ ] ClassDB.getUserConnectionActivity(UserName)
    - [ ] Public.getMyConnectionActivity()
    - [ ] ClassDB.getUserActivity(UserName)
    - [ ] Public.getMyActivity()
- [ ] Views
    - [x] Public.MyActivitySummary
    - [ ] Public.MyDDLActivity
    - [ ] Public.MyConnectionActivity
    - [ ] Public.MyActivity
    - [x] ClassDB.StudentActivityAll
    - [x] ClassDB.StudentActivityAnon
    - [x] ClassDB.StudentTable
    - [x] ClassDB.StudentTableCount


## Uninstall Scripts

- [ ] Ensure any new functions / objects are removed from a ClassDB database by `removeFromDB.sql`
- [ ] Ensure that `removeFromDB.sql` correctly reassigns user schemas. It will need to use `ClassDB.getSchemaName()`


## Documentation

- [ ] Criteria for when an object is a function vs. a view [(link to wip page)](https://github.com/DASSL/ClassDB/wiki/Function-Versus-View-%5BObject-Criteria%5D-(M2))
- [ ] Criteria for when an object is placed in the classdb schema vs. the public schema [(link to wip page)](https://github.com/DASSL/ClassDB/wiki/ClassDB-Schema-Versus-Public-Schema-%5BObject-Criteria%5D-(M2))
- [ ] Describe procedure for upgrading from version 1.0 of ClassDB to version 1.1.

## Version upgrade

- [ ] [List of changes to make](https://github.com/DASSL/ClassDB/wiki/M1-to-M2-Installation-Updgrade-Changes)  --**Rollo**
- [ ] `portV100Data.sql`: Script to port data from Version 1.0 to Version 1.1.0
- [ ] `dropV100Objects.sql`: Script to drop Version 1.0 that are no longer used in Version 1.1.0 
