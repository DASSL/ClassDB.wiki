This page lists the goals and tasks for ClassDB Milestone M2. Tasks completed in this milestone contribute to release/version 2.0.0.

The focus is on fixing issues and making sure the documentation is updated as issues are fixed and features are added. That is, **no code changes without corresponding changes to documentation**.

The tasks are designed to make it easier for instructors to track/understand student activity, as well as to make it easier for students to examine their own activity.

Please add tasks to lists in appropriate section. If a list or a section does not exist, add it. Choose a task to work on and write your last name at the end of the task text in bold. When the task is complete, place a check mark the task's list item.

## Issues
- [ ] Address issues marked for this milestone (no need to re-list issues here)

## User and team management

**Design**

- [x] [Design outline](https://github.com/DASSL/ClassDB/wiki/User-and-Team-Management-(M2)) --**Murthy** 

**Database**

- [x] ER Schema -- **Kelly**
- [ ] `addRoleBaseMgmt.sql`
  - [x] Table `RoleBase` --**Murthy**
- [ ] `addUserMgmt.sql`
  - [x] Tables `DDLActivity` and `ConnectionActivity` --**Murthy**
  - [x] View `User` -- **Kelly**
- [x] `addClassDBRolesMgmt.sql` -- **Figueroa**
  - [x] Views `Instructor`, `Student`, and `DBManager`

**Core Functions**

- [ ] `addRoleBaseMgmt.sql` -- **Murthy**
  - [x] `createRole`
  - [x] `revokeClassDBRole`
  - [x] `dropRole`

**GroupRole-specific Functions** 
- [x] `addClassDBRolesMgmt.sql` -- **Figueroa**
  - [x] Functions for students  
  - [x] Functions for instructors  
  - [x] Functions for DB managers  

**Other Functions** 
- [x] `addLogMgmt.sql` --**Rollo**
  - [x] `importLog`
  - [x] DDL logging trigger
- [ ] Prohibit `DROP SCHEMA` with DDL trigger

## Views and View-like Functions -- **Rollo**
[Full sepcifications](https://github.com/DASSL/ClassDB/wiki/Views-and-View-like-Functions-(M2))
- [x] Functions
    - [x] ClassDB.getUserActivitySummary(UserName)
    - [x] Public.getMyActivitySummary()
    - [x] ClassDB.getUserDDLActivity(UserName)
    - [x] Public.getMyDDLActivity()
    - [x] ClassDB.getUserConnectionActivity(UserName)
    - [x] Public.getMyConnectionActivity()
    - [x] ClassDB.getUserActivity(UserName)
    - [x] Public.getMyActivity()
- [x] Views
    - [x] Public.MyActivitySummary
    - [x] Public.MyDDLActivity
    - [x] Public.MyConnectionActivity
    - [x] Public.MyActivity
    - [x] ClassDB.StudentActivityAll
    - [x] ClassDB.StudentActivityAnon
    - [x] ClassDB.StudentTable
    - [x] ClassDB.StudentTableCount


## Uninstall Scripts

- [x] Ensure any new functions / objects are removed from a ClassDB database by `removeFromDB.sql`
- ~~[ ] Ensure that `removeFromDB.sql` correctly reassigns user schemas. It will need to use `ClassDB.getSchemaName()`~~ Not needed with new role base system


## Documentation

- [x] Criteria for when an object is a function vs. a view [(link to wip page)](Object-Type-Criteria)
- [x] Criteria for when an object is placed in the classdb schema vs. the public schema [(link to wip page)](Schema-Placement-Criteria)
- [x] [Description](Frequent-User-Views) of each frequent user view
- ~~[ ] Describe procedure for upgrading from version 1.0 of ClassDB to version 2.0.~~
- [x] [Version history](Version-History) of ClassDB --**Rollo**
- [x] Update [role creation flowchart](https://github.com/DASSL/ClassDB/wiki/createRole()-User-Schema-checks-and-actions) to match latest system behavior
- [ ] Check and update existing doc pages for M2, where necessary (feel free to add links as you start updating a page):
    - [x] [Home](Home) --No updated needed?
    - [x] [Adding Users](Adding-Users) --**Figueroa** --Page was heavily modified, could someone review? (Check off when done)
    - [x] [Changing Passwords](Changing-Passwords) --**Rollo**
    - [x] [Credits](Credits)
    - [x] [File list](File-List) --**Rollo**
    - [x] [Introduction](Introduction) --Quick-start has been updated with `addAllToXYZ.psql` scripts
    - [x] [Listing and Describing Tables](Listing-And-Describing-Tables) --**Rollo**
    - [x] [Managing Log Files](Managing-Log-Files) --**Rollo**
    - [x] [Managing User Connections](Managing-User-Connections) --**Rollo**
    - [x] [Removing Users](Removing-Users) --**Figueroa** --Page was heavily modified, could someone review? (Check off when done)
    - [x] [Revoking Roles](Revoking-Roles) - --**Figueroa** --New page, could someone review? (Check off when done)
    - [x] [Roles](Roles) -- **Figueroa**
    - [x] [Schemas](Schemas) --**Rollo**
    - [x] [Scripts](Scripts) --**Rollo**
    - [x] [Setup](Setup) --**Rollo** 
    - [x] [Student Limitations](Student-Limitations) --**Rollo**
    - [x] [Table of Contents](Table-Of-Contents) --Looks done, others should double check --Updated "Required Components" link, looks good now
    - [x] [Troubleshooting](Troubleshooting) --No updated needed? --Looks good
    - [x] [User Logging](Activity-Logging) --**Rollo**
    - [x] [Viewing Registered Users](Viewing-Registered-Users) --**Rollo**

~~## Version upgrade~~

~~- [ ] [List of changes to make](https://github.com/DASSL/ClassDB/wiki/M1-to-M2-Installation-Updgrade-Changes)  --**Rollo**~~
~~- [ ] `portV100Data.sql`: Script to port data from Version 1.0 to Version 2.0.0~~
~~- [ ] `dropV100Objects.sql`: Script to drop Version 1.0 that are no longer used in Version 2.0.0~~
