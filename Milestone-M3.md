This page lists the goals and tasks for ClassDB Milestone M3. Tasks completed in this milestone contribute to release/version 2.x (exact version number TBD).

Please attempt to add documentation as issues are fixed and features are added. 

Please add tasks to lists in appropriate section. If a list or a section does not exist, add it. Choose a task to work on and write your last name at the end of the task text in bold. When the task is complete, place a check mark the task's list item.

## Issues
- [ ] Add issues
  - [ ] Review [comments to PR 150](https://github.com/DASSL/ClassDB/pull/150) for possible issues
- [ ] Address issues marked for this milestone (no need to re-list issues here)

## Team management

### Create a team
- [ ] Add function `createTeam` to `addClassDBRolesMgmtCore.sql`
  - Same signature as `createStudent`, except first parameter is `teamName` and perhaps leave out parameter `fullName`
  - Call `createRole` to create server role: no change anticipated to `createRole`
  - Grant role `ClassDB_Team` to the team role
  - Grant instructors privileges to the team's schema: exactly (?) as is done with new student roles
  - No need to set connection limit or statement timeout 

### Revoke a team
- [ ] Revise function `revokeClassDBRole` to test isRoleKnown() instead of testing isUser()
- [ ] Add function `revokeTeam` to `addClassDBRolesMgmtCore.sql`
  - Similar functionality as `revokeStudent` except no changing connection limit or statement timeout

### Drop a team
- [ ] Add function `dropTeam` to `addClassDBRolesMgmtCore.sql`
  - Same signature as `dropStudent`, except first parameter is `teamName`
  - Same functionality as `dropStudent` except call `revokeTeam` instead of `revokeStudent`
- [ ] Add function `dropAllTeams` to `addClassDBRolesMgmtCore.sql`

### Manage team membership
- [ ] Add function `addToTeam(studentName, teamName)` to `addClassDBRolesMgmtCore.sql`
  - Assert `studentName` and `teamName` are actual student and team
  - Grant team to student
- [ ] Add function `removeFromTeam(studentName, teamName)` to `addClassDBRolesMgmtCore.sql`
  - Assert `studentName` and `teamName` are actual student and team
  - Remove student from team: details?
- [ ] Add function `removeAllFromTeam(teamName)` to `addClassDBRolesMgmtCore.sql`
  - Assert `teamName` is an actual team
  - Call `removeFromTeam(studentName, teamName)` for each member of team

### Views 

Add new view definitions to `addClassDBRolesViewsCore.sql`.

- [ ] Team: similar to view User except for teams
  - TeamName, MemberCount. It is possible to add aggregate DDLCount _etc._, but probably later 
- [ ] TeamMember: teams and members
  - TeamName, MemberName. will probably discover additional attributes as we implement
 
### Documentation
- [ ] Describe behavior of teams in Wiki page (possible future Docs page) -- **Figueroa**

## User management

- [ ] Possible use of OIDs to more reliably manage users, schemas, and other objects
  - Upon some research, there seems to be a potential issue with using OIDs as identifiers: they are likely to change if a server/DB is restored from a backup, since they depend on the order that objects (including non-ClassDB objects) are first created. - Figueroa

## Logging

**Connection logging**

- [ ] Log disconnections ([log_disconnections](https://www.postgresql.org/docs/9.6/static/runtime-config-logging.html)) --**Rollo**
- [ ] Add functions `isConnectionLoggingEnabled` and `isLoggingCollectorEnabled` to return the current state of connection `log_connections` and `logging_collector` respectively --**Rollo**

**DDL logging**

- [ ] Add function `isDDLoggingEnabled` to return the current state of DDL logging --**Rollo**

## Uninstall Scripts

- [ ] Ensure any new functions / objects are removed from a ClassDB database
  
## Documentation

- [ ] [Team management](Teams)

## Postgres Version upgrade

## Updating from Version 2.0
- [ ] Remove `ClassDB.PostgresLog` (now a temporary table)
- [ ] Remove `ClassDB.importConnectionLog(DATE)` (return type changed)