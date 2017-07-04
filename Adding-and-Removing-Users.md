# Adding and Removing Users

After [setting up](https://github.com/DASSL/ClassDB/wiki/Setup "ClassDB Wiki - Setup") an instance of ClassDB, instructors, students, and database managers can be added so that they can utilize ClassDB. Each of the three types of users has a [corresponding ClassDB role](https://github.com/DASSL/ClassDB/wiki/Roles "ClassDB Wiki - Roles"). When a user no longer needs to use the instance of ClassDB, they can be removed from the instance.

## Adding Users

Users can be added using one of three ClassDB functions. These functions are located in the `classdb` schema and can be executed by either an Instructor or DBManager.

### Instructors

An instructor can be created by calling the `createInstructor` function. This function takes three parameters:

- `instructorUserName` - **Required** - The username that the user will use to connect to the ClassDB instance
- `instructorName` - **Required** - The name for the user. This name will be stored for later reference
- `initialPwd` - **Optional** - an initial password for the user. If one is not provided, then the initial password defaults to the user name.

If we wanted to create an instructor named "Jessica Caldwell" with a username of caldwellj and the default initial password (their username), then the following query would be executed:

`SELECT classdb.createInstructor('caldwellj', 'Jessica Caldwell');`

### Students

### DBManagers

## Removing Users

### Instructors

### Students

#### Dropping all students

### DBManagers

## Viewing currently registered users


***

Andrew Figueroa  
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.  
Licensed to others under CC 4.0 BY-SA-NC: https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.
