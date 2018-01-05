M2 defines the schema to support both users and teams, but implements support only for users. Future support for teams will use role-based access control: create a role and schema for each team; adding/removing user to/from teams means adding/removing role membership

### ER Schema
- Entities: `Role`, `User`, `Team`, `DDLActivity`, `ConnectionActivity`
- Entity `Role` is a "base class" of sorts for users and teams
- Attributes of `Role`: `RoleName`, `FullName`, `SchemaName`, `ExtraInfo`
- `ExtraInfo` represents any additional info instructors wish to maintain
- Derived attributes in `User` entity: `IsInstructor`, `IsStudent`, `IsDBManager`, `HasClassDBRole`, `DDLCount`, `LastDDLObject`, `LastDDLActivityAtUTC`, `ConnectionCount`, `LastConnectionAtUTC`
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
    - `DDLCount`, `LastDDLObject`, and `LastDDLActivityAtUTC` are aggregates over table `DDLActivity`
    - `ConnectionCount` and `LastConnectionAtUTC` are aggregates over table `ConnectionActivity`
- Views `Instructor`, `Student`, and `DBManager` includes rows in `User` where the appropriate `IsXYZ` flag is `TRUE`
  - Three views in all
  - Each view leaves out the `IsXYZ` flag it tests, because that attribute is `TRUE` by definition for view content. For example, the view `Student` only contains rows in `User` where `IsStudent` is `TRUE`, and will exclude `IsStudent` from its schema
  - All views omit `HasClassDBRole`, because that attribute is `TRUE` by definition for view content