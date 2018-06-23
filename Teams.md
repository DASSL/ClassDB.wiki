[ClassDB Home](Home) \| [Table of Contents](Table-of-Contents)

---
# Teams

_Author: Andrew Figueroa_

ClassDB allows the creation of "teams". These teams allow students to easily 
collaborate with one another through the use of shared spaces. Students can be 
added to a team, at which point they will have full access to data within the 
team's shared space. There is no limit to the number of teams that can be 
created, nor is there a limit on the number of members a team may have. Any 
student may also be a member of multiple teams.

Only instructors have read access on all teams within an instance of ClassDB. 
Instructors and DB managers, but not students, can manage team memberships. See 
[ClassDB's Roles page](Roles) for more information on the privileges that each 
type of user has in an instance of ClassDB.

## Creating a Team

The following function allows for the creation of a ClassDB team. Data types of
parameters have been modified from their internal referential representation to 
their effective types.

```
ClassDB.createTeam(teamName VARCHAR(63),
                   schemaName VARCHAR(63) DEFAULT NULL,
                   extraInfo VARCHAR DEFAULT NULL,
                   okIfRoleExists BOOLEAN DEFAULT TRUE,
                   okIfSchemaExists BOOLEAN DEFAULT TRUE)
```
The following is a description of the parameters that are used during the 
creation of a team:

| Parameter Name and Effective Data Type | Default Value | Notes |
|----------------------------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `teamName`: `VARCHAR(63)` | None - **required parameter** | The name of the team. This same value will be used to maintain records on the server instance (the _server role_). This value should follow the rules for [SQL Identifiers in Postgres](https://www.postgresql.org/docs/9.6/static/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS).<br/><br/>If no server role matches `teamName`, then a server role is created with this name.<br/><br/>If a server role matching `teamName` does exist on the server, then if `okIfRoleExists` is false, an EXCEPTION is raised. Otherwise, if `okIfRoleExists`, the function will raise a NOTICE, but continue creating the team.<br/><br/>Regardless of the value of `okIfRoleExists`, if the role already exists on the server, the password for the role (if any) is not changed.<br/><br/>An EXCEPTION will also be raised if a user with the same name was already known to ClassDB |
| `fullName`:`VARCHAR` | `teamName` - **Subject to change** | The team's full or "display" name, or some other identifying information that should be stored for later reference. |
| `schemaName`: `VARCHAR(63)` | `NULL` | The name of the schema that should be assigned to the team being created. This value should follow the rules for [SQL Identifiers in Postgres](https://www.postgresql.org/docs/9.6/static/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS). If `NULL`, the default value, then `teamName` is used as the schema name.<br/><br/>If a schema matching `schemaName` does not exists in the database ClassDB is installed in, it is created and ownership of the schema is assigned to the role matching `teamName`.<br/><br/>If a schema matching `schemaName` does exist in the database, then if `okIfSchemaExists` is false, an EXCEPTION is raised. Otherwise, if `okifSchemaExists` is true, then it is verified that the team being created has ownership of that schema. If they do not, an EXCEPTION is raised. |
| `extraInfo`: `VARCHAR` | `NULL` | Any additional information that is desired to be stored, such as a full name or description for the team |
| `okIfRoleExists`: `BOOLEAN` | `TRUE` | If `TRUE`, then no EXCEPTION is raised by the function if a role matching `teamName` already exists on the server. |
| `okIfSchemaExists`: `BOOLEAN` | `TRUE` | If `TRUE`, then no EXCEPTION is raised by the function if a schema matching `schemaName` already exists on the server AND the role matching `teamName` is the owner of the schema. |

### Examples

## Managing Team Membership

### Adding a student

### Removing a student

## Listing Registered Teams

## Revoking a Team

## Dropping a Team

---