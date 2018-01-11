M2 defines the schema to support both users and teams, but implements support only for users. Future support for teams will use role-based access control: create a role and schema for each team; adding/removing user to/from teams means adding/removing role membership

### ER Schema
- Entities: `Role`, `User`, `Team`, `DDLActivity`, `ConnectionActivity`
- Entity `Role` is a "base class" of sorts for users and teams
- Attributes of `Role`: `RoleName`, `FullName`, `SchemaName`, `ExtraInfo`
- `ExtraInfo` represents any additional info instructors wish to maintain
- Derived attributes in `User` entity: `IsInstructor`, `IsStudent`, `IsDBManager`, `HasClassDBRole`, `DDLCount`, `LastDDLObject`, `LastDDLOperation`, `LastDDLActivityAtUTC`, `ConnectionCount`, `LastConnectionAtUTC`
  - Attrribute `HasClassDBRole` is `TRUE` if `IsInstructor` or `IsStudent` or `IsDBManager` is `TRUE`
  - `DDLActivity` and `ConnectionActivity` are weak entities of `User`

### Physical design
- Entity `Role` becomes table `RoleBase`: Add attribute `IsTeam` to denote if a row represents a team
  - No need to store information such as "user type" because a user with appropriate privilege can create/drop users without using our functionality
- Roles recorded in table `RoleBase` are "known roles": we can only manage known roles
- Tables for `DDLActivity` and `ConnectionActivity` do not need primary keys
  - The time stamp field in `DDLActivity` is the "statement start time stamp"
  - The time stamp field in `ConnectionActivity` is the "connection accepted time"
- View `User` includes rows in `RoleBase` where `IsTeam` is `FALSE`
    - Adds derived attributes
    - `IsInstructor`, `IsStudent`, `IsDBManager` are values returned by `pg_catalog.pg_has_role(RoleName,`
                                 `classDBRoleName, 'member')`
    - `DDLCount`, `LastDDLObject`, `LastDDLOperation` and `LastDDLActivityAtUTC` are aggregates over table `DDLActivity`
    - `ConnectionCount` and `LastConnectionAtUTC` are aggregates over table `ConnectionActivity`
- Views `Instructor`, `Student`, and `DBManager` includes rows in `User` where the appropriate `IsXYZ` flag is `TRUE`
  - Three views in all
  - Each view leaves out the `IsXYZ` flag it tests, because that attribute is `TRUE` by definition for view content. For example, the view `Student` only contains rows in `User` where `IsStudent` is `TRUE`, and will exclude `IsStudent` from its schema
  - All views omit `HasClassDBRole`, because that attribute is `TRUE` by definition for view content

### Functions

**Basic user management**

- `createRole(roleName, fullName, isTeam, schemaName, extraInfo, okIfRoleExists, okIfSchemaExists, initialPwd)`
- `revokeClassDBRole(userName, classdbRoleName)`
  - Applies only to users; not to teams
  - Only revokes role membership from one of the three ClassDB roles: instructor, student, dbmanager
  - Does **not** drop role, because dropping requires additional choices (see function `dropRole`)
- `dropRole(roleName, dropFromServer, okIfClassDBRoleMember, objectsDisposition, newObjectsOwnerName)`
  - Deletes role's row from `RoleBase` and optionally drops server role (if one exists)
  - `objectsDisposition` says what to do with objects owned if server role is dropped: `as_is`, `drop`, `drop_cascade`, `assign`, `assign_i`, `assign_m`,
  - `newObjectsOwnerName` is the server role who becomes the new owner of objects: used only if `objectsDisposition` is `reassignToAnotherRole`


**Instructor/Student/DBManager management** (only student-management shown for illustration)

- `createStudent(userName, fullName, schemaName, extraInfo, okIfRoleExists, okIfSchemaExists, initialPwd)`
  - Calls `createRole` with `FALSE` for isTeam and then does student-specific things
- `revokeStudent(userName)`
  - Asserts userName is a known student
  - Calls `revokeRole` and then does student-specific things
- `dropStudent(userName, okIfClassDBRoleMember, objectsDisposition, newObjectsOwnerName)`
  - Asserts userName is a known student
  - Calls `dropRole` and then does student-specific things
- `dropAllStudents(objectsDisposition, newObjectsOwnerName)`
  - Calls `dropStudent` for all known students
- Similar functions for instructors  
- Similar functions for DB managers
- Functions `IsInstructor(userName)`, `IsStudent(userName)`, and `IsDBManager(userName)`
