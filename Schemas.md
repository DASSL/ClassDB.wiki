# Schemas

Every user in an instance of ClassDB receives their own schema, where they can perform operations on database objects that they have created. This schema is created with the same name as the user's database username. This "personal" schema is also referred to as the `$user` schema.

The `public` schema is a special schema that can be read by any ClassDB user, but only modified by Instructors.

## User Schemas

Every user has "all" privileges on their `$user` schema. They can create, modify, and delete objects within their schema without affecting any other user's usage of the database.

A user's default search path is set to '$user, public', which means that database objects will first be searched for in their `$user` schema, followed by the public schema

It is important to note that the `$user` schema is not technically owned by the user that it corresponds to. Instead, it is owned by the `ClassDB` role. This prevents users from either inadvertently or purposefully altering the name or owner of their schema, or dropping the schema altogether. This does not otherwise affect the usage of the schema.

### Special note for Student schemas

## Public schema

***
roles.md - ClassDB Documentation

Andrew Figueroa, Sean Murthy  
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.  
Licensed to others under CC 4.0 BY-SA-NC:  
https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.
