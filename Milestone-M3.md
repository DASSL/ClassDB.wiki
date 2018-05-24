This page lists the goals and tasks for ClassDB Milestone M3. Tasks completed in this milestone contribute to release/version 2.x (exact version number TBD).

The focus is on fixing issues and making sure the documentation is updated as issues are fixed and features are added. That is, in general, **no code changes without corresponding changes to documentation**.

Please add tasks to lists in appropriate section. If a list or a section does not exist, add it. Choose a task to work on and write your last name at the end of the task text in bold. When the task is complete, place a check mark the task's list item.

## Issues
- [ ] Address issues marked for this milestone (no need to re-list issues here)

## User and Team management

**Design**

- [ ] Possible use of OIDs to more reliably manage users, schemas, and other objects
- [ ] Teams

**Database**

- [ ] ER Schema
- [ ] `addRoleBaseMgmt.sql`
  - [ ] Table `RoleBase` --**Murthy**
- [ ] `addUserMgmt.sql`
  - [ ] Tables `DDLActivity` and `ConnectionActivity`
  - [ ] Views `User` and `Team`
- [ ] `addClassDBRolesMgmt.sql`
  - [ ] Views `Instructor`, `Student`, and `DBManager`

**Core Functions**

- [ ] `addRoleBaseMgmt.sql`
  - [ ] `createRole`
  - [ ] `revokeClassDBRole`
  - [ ] `dropRole`

**GroupRole-specific Functions** 
- [ ] `addClassDBRolesMgmt.sql`
  - [ ] Functions for teams

**Other Functions** 
- [ ] Prohibit `DROP SCHEMA` with DDL trigger

## Uninstall Scripts

- [ ] Ensure any new functions / objects are removed from a ClassDB database


## Documentation

- [ ] Team management

## Postgres Version upgrade