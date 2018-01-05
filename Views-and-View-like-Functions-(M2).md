- ClassDB.getUserActivitySummary(UserName)
    - Proposed new function for getting an activity summary for a single supplied user
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`
    - Columns:
        - `DDLCount`, `LastDDLObject`, `LastDDLActivityAtUTC`, `ConnectionCount`, `LastConnectionAtUTC` from `ClassDB.User`

- Public.getMyActivitySummary()
    - Proposed new name for `Public.MyActivity()`. Queries `ClassDB.getUserActivitySummary` for the session user only
    - The new names leave room for functions / views that display the entire DDL and connection activity logs for each user
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`, `ClassDB_Student`
    - Queries: `ClassDB.getUserActivitySummary(session_user)`
    - Columns:
        - All from `ClassDB.getUserActivitySummary(session_user)`

- ClassDB.StudentActivityAll
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`
    - Columns:
        - `UserName`, `LastDDLActivityAtUTC`, `LastDDLOperation`, `LastDDLObject`, `DDLCount`, `LastConnectionAtUTC`,`ConnectionCount` from `ClassDB.User`

- ClassDB.StudentActivityAnon
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.StudentActivityAll`
    - Columns: All from `ClassDB.StudentActivityAll` except `UserName`

- Public.MyActivitySummary
    - Proposed new name for `Public.MyActivity`
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`, `ClassDB_Student`
    - Queries: `ClassDB.getMyActivitySummary`
    - Columns: All from `Public.getMyActivitySummary()`

- ClassDB.StudentTable
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`, `INFORMATION_SCHEMA.Tables`
    - Columns:
        - `UserName`: `Table_Schema` from `INFORMATION_SCHEMA.Tables`
        - `TableName`: `Table_Name` from `INFORMATION_SCHEMA.Tables`
        - `TableType`: `Table_Type` from `INFORMATION_SCHEMA.Tables`

- ClassDB.StudentTableCount
    - Owned by: `ClassDB`
    - Accessible to: `ClassDB_Instructor`
    - Queries: `ClassDB.User`, `INFORMATION_SCHEMA.Tables`
    - Columns:
        - `UserName`: `Table_Schema` from `INFORMATION_SCHEMA.Tables`
        - `TableCount`: `COUNT(*)` of result