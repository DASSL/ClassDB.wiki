# Users
***
## Overview

There are four types of users involved with ClassDB:

* A *DBMS provided* database Owner/Administrator, such as the `superuser` [role in PostgreSQL]( https://www.postgresql.org/docs/9.6/static/sql-createrole.html "CREATE ROLE: SUPERUSER - PostgreSQL.org").

* `DBManager` - a ClassDB created role that is intended for users who perform administrative tasks on a ClassDB instance, but do not require privileges outside of objects or users managed by ClassDB.

* `Instructor` - a ClassDB created role used for instructors of courses that use ClassDB

* `Student` - a ClassDB created role intended for students of courses that use ClassDB

Each user created by ClassDB is assigned their own schema where they can perform Create, Read, Update, and Delete operations on objects within that schema. This schema will herein be referred to as the `$user` schema.

A user may be a member of more than one of the roles created by ClassDB, in which case they will have the privileges and restrictions of both roles. In situations where privileges, restrictions, or configurations differ between the roles that the user is a member of, those of role that was assigned last take hold. However, privileges supersede restrictions, as the more permissive role will be used in such a situation.


## DBMS Owner/Administrator

This type of user is generally only used during the setup process of ClassDB. Likewise, this is the only type of user that is allowed to modify the configuration of an instance of ClassDB. The user who runs the [[ClassDB Setup]] will become the owner of all objects that make up an instance of ClassDB, and all objects that are created by ClassDB. These objects include the tables and procedures that manage an instance of ClassDB, and all roles, schemas, and tables created by the procedures of ClassDB. As the owner of these objects, this user has the ability to make modifications that can break an instance of ClassDB. As usual, care should be used when operating under this role. Practically all day-to-day operations of ClassDB can be performed without needing to use this role.

In a PostgreSQL instance of ClassDB, this user is required to be a role with the `superuser` privilege. This is because in PostgreSQL, only a `superuser` role can create an [Event Trigger](https://www.postgresql.org/docs/current/static/sql-createeventtrigger.html "CREATE EVENT TRIGGER - PostgreSQL.org"), which is required in order to [[Monitor User Activity|Monitoring User Activity in PostgreSQL]].

## DBManager

A DBManager is a type of user who performs administrative tasks for an instance of ClassDB. This  type of user is responsible for creating and managing all roles created by ClassDB, including other DBManagers. Therefore, it is required that there always be at least one DBManager. Although a DBManager cannot fully break an instance of ClassDB, they do have the ability to drop all users and data located in an instance of ClassDB, so granting access to this role should not be done lightly.

### ClassDB Capabilties

* [[Create and drop|Managing Users]] DBManagers, Instructors, and Students
* [[Reset a user's password|Managing Users]]

### Privileges

* All on `$user` schema
* All on `classdb` schema
* All on `public` schema


## Instructor

As the name implies, users who have the Instructor role will typically be instructors in a course that uses an instance of ClassDB. Instructors are allowed to read from `$user` schemas belonging to Students and view user activity. They also have the ability to add or remove Students.

### ClassDB Capabilities

* [[Create and drop|Managing Users]] Students

### Privileges

* All on `$user` schema
* All on `public` schema
* Read on `classdb` schema
* Read on Students `$user` schemas


## Student

Students will typically be students in a course that uses an instance of ClassDB. Students have the fewest privileges of all roles. In a well organized setup, the instance of ClassDB should be completely invisible to Students. Instead, from their perspective, they will simply be using a database to experiment with queries. Unlike other roles, Students may be limited in the number of connections they can have open, and by the amount of time that a query they execute can run. These two limits exist to reduce the impact that any one student has on a server running an instance of ClassDB. 

### ClassDB Capabilities

None

### Privileges

* All on `$user` schema
* Read on `public` schema

### Restrictions

* Optional [[connection limit|Configuring ClassDB]]
* Optional [[query timeout|Configuring ClassDB]]

## Other Notes

Having "all" privileges on an object does not include ownership. This means that merely having all privileges on a schema is not sufficient to drop said schema. Also, it does not include "all" privileges on objects in the schema that were not created by the same user.