# Adding and Removing Users

After [setting up](https://github.com/DASSL/ClassDB/wiki/Setup "ClassDB Wiki - Setup") an instance of ClassDB, instructors, students, and database managers can be added so that they can utilize ClassDB. Each of the three types of users has a [corresponding ClassDB role](https://github.com/DASSL/ClassDB/wiki/Roles "ClassDB Wiki - Roles"). When a user no longer needs to use the instance of ClassDB, they can be removed from the instance.

## Adding Users

Users can be added by using one of three ClassDB functions. These functions are located in the `classdb` schema and can be executed by either an Instructor or DBManager.

Each of the three functions creates a user on the server that runs the instance of ClassDB, creates a [`$user` schema](https://github.com/DASSL/ClassDB/wiki/Schemas "ClassDB Wiki - Schemas) for them and assigns appropriate privileges on that schema, and grants them the corresponding role for that type of user, registering them if appropriate.

### Instructors

An Instructor can be created by calling the `createInstructor` function. This function takes three parameters, which are all case-sensitive:

- `instructorUserName` - **Required** - The username that the user will use to connect to the ClassDB instance
- `instructorName` - **Required** - The name for the user. This name will be stored for later reference
- `initialPwd` - **Optional** - an initial password for the user. If one is not provided, then the initial password defaults to the user name.

To create an instructor named "Jessica Caldwell" with a username of caldwellj and with a default initial password (their username), the following query should be executed:

`SELECT classdb.createInstructor('caldwellj', 'Jessica Caldwell');`

To create the above user, but with an initial password of 'LV8jzugmfFBF', then the following would be executed:

`SELECT classdb.createInstructor('caldwellj', 'Jessica Caldwell', 'LV8jzugmfFBF');`

### Students

A Student can be created by calling the `createStudent` function. This function takes four parameters, which are all case-sensitive:

- `studentUserName` - **Required** - The username that the user will use to connect to the ClassDB instance
- `studentName` - **Required** - The name for the user. This name will be stored for later reference
- `schoolID` - **Optional** - The school issued ID that has been assigned to the Student. If provided, it will be stored for later reference
- `initialPwd` - **Optional** - an initial password for the user. If one is not provided, then the initial password defaults to the user name.

To create a Student named "Emmett Bell" with a username of bell001, without a school ID, and with a default initial password, the following query would be executed:

`SELECT classdb.createStudent('bell001', 'Emmett Bell');`

To create the above student while providing a school issued ID of 'B584452' to be stored, but still with a default password, the following would be executed:

`SELECT classdb.createStudent('bell001', 'Emmett Bell', 'B584452');`

To create the student with an initial password of 'w18nwMcK&606', while still providing the same ID, the following should be executed:

`SELECT classdb.createStudent('bell001', 'Emmett Bell', 'B584452', 'w18nwMcK&606');`

Finally, if we wanted to create the student with the above initial password, but not provide a school issued ID, the following would be executed:

`SELECT classdb.createStudent('bell001', 'Emmett Bell', NULL, 'w18nwMcK&606');`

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
