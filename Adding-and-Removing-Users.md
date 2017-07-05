# Adding and Removing Users

After [setting up](https://github.com/DASSL/ClassDB/wiki/Setup "ClassDB Wiki - Setup") an instance of ClassDB, instructors, students, and database managers can be added so that they can utilize ClassDB. Each of the three types of users has a [corresponding ClassDB role](https://github.com/DASSL/ClassDB/wiki/Roles "ClassDB Wiki - Roles"). When a user no longer needs to use the instance of ClassDB, they can be removed from the instance.

## Adding Users

Users can be added by using one of three ClassDB functions. These functions are located in the `classdb` schema and can be executed by either an Instructor or DBManager.

Each of the three functions creates a user on the server that runs the instance of ClassDB, creates a [`$user` schema](https://github.com/DASSL/ClassDB/wiki/Schemas "ClassDB Wiki - Schemas") for them and assigns appropriate privileges on that schema, and grants them the corresponding role for that type of user, registering them if appropriate.

User names must be unique among all users on the server, even ones that have not been created by ClassDB. These user names are case-sensitive, however, it may be a better choice to keep them all lowercase, in order to improve ease of use and compatibility with non-ClassDB facilities. See [PostgreSQL.org - Identifiers and Key Words](https://www.postgresql.org/docs/9.1/static/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS) for more information on this behavior and PostgreSQL identifiers.

### Instructors

An Instructor can be created by calling the `createInstructor` function. This function takes three parameters, which are all case-sensitive:

- `instructorUserName` - **Required** - The username that the user will use to connect to the ClassDB instance
- `instructorName` - **Required** - The name of the user. This name will be stored for later reference
- `initialPwd` - **Optional** - The initial password for the user. If one is not provided, then the initial password defaults to the user name.

To create an instructor named "Jessica Caldwell" with a username of "caldwellj" and with a default initial password (their username), the following query should be executed:

```
SELECT classdb.createInstructor('caldwellj', 'Jessica Caldwell');
```

To create the above user, but with an initial password of "LV8jzugmfFBF"'", then the following would be executed:

```
SELECT classdb.createInstructor('caldwellj', 'Jessica Caldwell', 'LV8jzugmfFBF');
```

### Students

A Student can be created by calling the `createStudent` function. This function takes four parameters, which are all case-sensitive:

- `studentUserName` - **Required** - The username that the user will use to connect to the ClassDB instance
- `studentName` - **Required** - The name of the user. This name will be stored for later reference
- `schoolID` - **Optional** - The school issued ID that has been assigned to the Student. If provided, it will be stored for later reference
- `initialPwd` - **Optional** - The initial password for the user. If one is not provided, then the initial password defaults to the user name

To create a Student named "Emmett Bell" with a username of bell001, without a school ID, and with a default initial password, the following query would be executed:

```
SELECT classdb.createStudent('bell001', 'Emmett Bell');
```

To create the above student while providing a school issued ID of "B584452" to be stored, but still with a default password, the following would be executed:

```
SELECT classdb.createStudent('bell001', 'Emmett Bell', 'B584452');
```

To create the student with an initial password of "w18nwMcK&606", while still providing the same ID, the following should be executed:

```
SELECT classdb.createStudent('bell001', 'Emmett Bell', 'B584452', 'w18nwMcK&606');
```

Finally, if we wanted to create the student with the above initial password, but not provide a school issued ID, the following would be executed:

```
SELECT classdb.createStudent('bell001', 'Emmett Bell', NULL, 'w18nwMcK&606');
```

### DBManagers

A DBManager can be created by calling the `createDBManager` function. This function takes three parameters, which are all case-sensitive:

- `managerUserName` - **Required** - The username that the user will use to connect to the ClassDB instance
- `managerName` - **Required** - The name for the user
- `initialPwd` - **Optional** - The initial password for the user. If one is not provided, then the initial password defaults to the user name

To create a DBManager named "Emilio Martin" with a username of martine and with a default initial password (their username), the following query should be executed:

```
SELECT classdb.createDBManager('martine', 'Emilio Martin');
```

To create the above user, but with an initial password of 'Cid8&88#M8Y8', then the following would be executed:

```
SELECT classdb.createDBManager('martine', 'Emilio Martin', 'Cid8&88#M8Y8');
```

## Removing Users

Users can be removed by calling the appropriate ClassDB function for the type of user. Dropping a user will drop their `$user` schema and the objects contained within, remove them from the server, and deregister them if appropriate. It is not possible to remove the role that is currently being used. To remove the last ClassDB user (which will be an Instructor or DBManager), it is necessary to call the appropriate function from the role that ran the setup script, or a superuser.

### Instructors

Instructors can be dropped by calling the `dropInstructor` function. This function takes one case-sensitive parameter:

- `userName` - The user name of the Instructor that is being removed

To remove an Instructor with a user name of "caldwellj", the following query should be executed:

```
SELECT classdb.dropInstructor('caldwellj');
```

Removing an Instructor will also remove their entry from the `classdb.Instructor` table (deregistering them).

### Students

Students can be dropped by calling the `dropStudent` function. This function takes one case-sensitive parameter:

- `userName` - The user name of the Student that is being removed

To remove a Student with a user name of "bell001", the following query should be executed:

```
SELECT classdb.dropStudent('bell001');
```

Removing a Student will also remove their entry from the `classdb.Student` table (deregistering them).

#### Dropping all students

In order to easily remove all students registered in an instance of ClassDB, a function for dropping all Students has been provided, dropAllStudents. This function does not take any parameters and can be run by either an Instructor or DBManager.

It is run by executing the following query:

```
SELECT classdb.dropAllStudents()`;
```

Only students currently registered in the current ClassDB database will be dropped.

### DBManagers

DBManagers can be dropped by calling the `dropDBManager` function. This function takes one case-sensitive parameter:

- `userName` - The user name of the DBManager that is being removed

To remove a DBManager with a user name of "martine", the following query should be executed:

```
SELECT classdb.dropDBManager('martine');
```

## Viewing currently registered users

The classdb.Instructor and classdb.Student tables hold entries for the currently registered Instructor and Students, respectively. Any Instructor or DBManager is able to read the values from these tables. They can also modify the name for any Instructor or Student, and modify the schoolID for any student.

To retrieve a list of currently registered Instructors, the following query would be run:

```
SELECT *
FROM classdb.Instructor;
```

Likewise, to obtain a list of currently registered Students:

```
SELECT *
FROM classdb.Student;
```

***
Andrew Figueroa  
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.  
Licensed to others under CC 4.0 BY-SA-NC: https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.
