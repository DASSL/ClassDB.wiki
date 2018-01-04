This wiki page contains a flowchart representing the proposed checks and corresponding actions that will be done during the creation of a ClassDB user/role in M2.

## Flow chart
![Flowchart.png](https://lh6.googleusercontent.com/jJ9lWy0Jooyu3RZDGOS2P9uzoqYaRtiLI16tDJbpnaJ5AeGSOEap7j3hGywWciX3OhYWFB9xSmQvH6KK403N=w1910-h1985-rw)

[Exported HTML version](https://drive.google.com/file/d/1TqHNzDUxd0j7NR7ZDg6io9_IQrXoZl2J/view?usp=sharing)

## Checks

- _Does role 'usr' exist in pg_catalog.pg_roles?_ - Implemented in M1 by calling `classdb.isRoleDefined(roleName)`
  - Sidenote: This function name is now somewhat unclear, may want to rename to something such as `isServerRoleDefined(roleName)`

- _Does role 'usr' exist in classdb.RoleBase?_ - N/A in M1, not yet implemented in M2
  - Options: Checking result of an `EXISTS` statement within `classdb.createRole`, or same statement, but in a helper function

- _Does schema 'usr' exist in pg_catalog.pg_namespace?_ - Implemented in M1 by checking the result of an `EXISTS` statement, not yet modified in M2

- _Do role 'usr' and ClassDB roles have proper privileges to schema 'usr'?_ - Not implemented in M1, not yet implemented in M2
  - ClassDB should be the owner of the schema, 'usr' should have `ALL PRIVILEGES` (In practice, this results having 'Usage' and 'Create' privileges.)
  - Should probably be implemented as a helper function, due to needing to check several properties
  - `has_schema_privilege(user, schema, privilege)` will likely be useful. Checking for ownership may require checking the `pg_catalog.pg_namespace` view (see below)


Output of `SELECT * FROM pg_catalog.pg_namespace;` on a clean installation of ClassDB on PG 9.6 with one student (`teststu`):

```
classdb_0102=# SELECT * FROM pg_catalog.pg_namespace;
      nspname       | nspowner |                                                 nspacl
--------------------+----------+---------------------------------------------------------------------------------------------------------
 pg_toast           |       10 |
 pg_temp_1          |       10 |
 pg_toast_temp_1    |       10 |
 pg_catalog         |       10 | {postgres=UC/postgres,=U/postgres}
 information_schema |       10 | {postgres=UC/postgres,=U/postgres}
 public             |       10 | {postgres=UC/postgres,=U/postgres,classdb_instructor=C/postgres}
 classdb            |       10 | {postgres=UC/postgres,classdb=UC/postgres,classdb_instructor=UC/postgres,classdb_dbmanager=UC/postgres}
 teststu            |    26416 | {classdb=UC/classdb,teststu=UC/classdb,classdb_instructor=U/classdb}
(8 rows)
```
See documentation for [`pg_namespace`](https://www.postgresql.org/docs/9.6/static/catalog-pg-namespace.html), and [`pg_authid`](https://www.postgresql.org/docs/9.6/static/catalog-pg-authid.html)

## Actions

- _createRole('usr'...) called_ - Sample call, `'usr'` is the role that is currently being attempted to be added to ClassDB. This is called whenever an Instructor, DBManager, Student is to be created

- _Create role 'usr', add to classdb.RoleBase_ - Only role is created in M1, Adding to RoleBase not yet implemented in M2

- _Create schema 'usr' and assign schema to role 'usr'_ - Implemented in M1, No changes needed for M2 (currently)

## Messages

In M1, only `NOTICE`s are raised in _some _non-default scenarios, and the conditions in which they are raised in are not strictly defined. M2 seeks to define when these messages are raised, and document the conditions that led up to them.

- _Raise EXCEPTION: "Role 'usr' already exists"_ - okIfRoleExists was false, so an exception should be raised if the role already exists, regardless of whether it is known to this instance of ClassDB

- _Raise NOTICE: "Previously existing role 'usr' added to ClassDB"_ - The role being created already exists on the server, but is not known to this instance of ClassDB. This registers the role with ClassDB (adds it to the `RoleBase` table), but raises a `NOTICE` in case this wasn't planned 
  - This `NOTICE` may not be necessary

- _Raise EXCEPTION: "Schema 'usr' already exists"_ - The schema that should correspond to the newly created user already existed, since `okIfSchemaExists` was false, an exception should be raised

- _Raise EXCEPTION: "Schema 'usr' already exists, but is not managed by ClassDB"_ - The schema that should correspond to the newly created user already existed, but did not have appropriate privileges. It should have been owned by the `classdb` role, and the user being created should have 'Usage' and 'Create' privileges on the schema.
  - If `classdb` was the owner of the schema, then it would be possible to assign privileges to the newly created user, but this may not be appropriate.

