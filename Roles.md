# Overview

There are four types of roles involved with ClassDB:

* `ClassDB` - a role that is used for internal ClassDB operations and privileges management

* `Instructor` - used for instructors of courses that use ClassDB

* `DBManager` - intended for users who are not instructors, but still perform administrative tasks on an instance of ClassDB

* `Student` - intended for students of courses that use ClassDB

Each user created by ClassDB is assigned their own schema where they can perform Create, Read, Update, and Delete (CRUD) operations on objects within that schema. This schema will usually be referred to as the `$user` schema.

A user may be a member of more than one of the roles created by ClassDB, in which case they will have the privileges and restrictions of both roles. In situations where configurations differ between the roles that the user is a member of, those of role that was assigned last take hold. However, privileges supersede restrictions, as the more permissive role will be used in such a situation.


## ClassDB

## Instructor

As the name implies, users who have the Instructor role will typically be instructors in a course that uses an instance of ClassDB. Instructors are allowed to read from `$user` schemas belonging to Students and view user activity. They also have the ability to add or remove DBManagers, Students, and other Instructors.

### ClassDB Capabilities

* Create and drop Instructors, DBManagers, and Students
* Reset a user's password

### Privileges

* All on `$user` schema
* All on `public` schema
* All on `classdb` schema
* Read on Students `$user` schemas

## DBManager

A DBManager is a type of user who performs administrative tasks for an instance of ClassDB, but is not officially an instructor. It is not necessary to have a DBManager within an instance of ClassDB. Generally, a DBManager has all of the same privileges and restrictions of an instructor, but does not have read access on the $user schema of Student roles.

### ClassDB Capabilties

* Create and drop Instructors, DBManagers, and Students
* Reset a user's password

### Privileges

* All on `$user` schema
* All on `classdb` schema
* All on `public` schema


## Student

Students will typically be students in a course that uses an instance of ClassDB. Students have the fewest privileges of all roles. In a well organized setup, the instance of ClassDB should be completely invisible to Students. Instead, from their perspective, they will simply be using a database to experiment with queries or complete assignments. Unlike other roles, Students may be limited in the number of connections they can have open, and by the amount of time that a query they execute can run. These two limits exist to reduce the impact that any one student has on a server running an instance of ClassDB. 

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