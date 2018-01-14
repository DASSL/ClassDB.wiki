[ClassDB Home](Home) \| [Table of Contents](Table-of-Contents)

---
# Frequent User Views

_Author: Steven Rollo_

ClassDB v2.0.0 adds several 'Frequent User Views', a set of functions and views providing ClassDB users with a simplified interface summarizing user data and activity. Some of these objects are intended to be used only by instructors, while some are intended for use by any ClassDB user.

## Overview
All of the Frequent User Views are derived from the core ClassDB objects in the `ClassDB` schema. This poses an issue, since several of these views are intended for student use, but students cannot access the ClassDB schema. To solve this issue, we developed two sets of criteria. [The first](Object-Type-Criteria) details when an object should be a function versus a view, and [the second](Schema-Placement-Criteria) details when an object should be placed in the `ClassDB` schema versus the `public` schema.

Using these criteria, we developed the solution summarized below:
- Objects intended for use by end-users, particularly students, should be views
- Objects only need be functions if they access other objects the invoker does not have permission to access
- Only objects that are directly accessible to students should be placed in the `public` schema
- Thus, objects accessible to students, but requiring elevated permissions should consist of three parts:
  1. A function in the `ClassDB` schema that access restricted objects
  2. A function in the `public` schema executable by students, using `SECURITY DEFINER` to maintain access to `ClassDB`
  3. A view in the `public` schema the presents the public function as a view

A summary of the Frequent User Views developed is below. Objects that work together to provide the same `view` are grouped together.

## Instructor and DBManager Views

### `ClassDB.StudentActivityAll`
This view displays a list of all students in the current database, along with a summary of their connection and DDL activity. All data is taken from `ClassDB.Student`.

| Column | Type | Description |
| ------ | ---- | ----------- |
| `UserName` | `ClassDB.IDNameDomain` | The student's user name |
| `DDLCount` | `BIGINT` | The total number of DDL operations the student has performed |
| `LastDDLOperation` | `VARCHAR` | The last DDL operation the student performed (ex. `CREATE TABLE`) |
| `LastDDLObject` | `VARCHAR` | The schema-qualified name of the object modified by the student's last DDL operation |
| `LastDDLActivityAt` | `TIMESTAMP` | The time (at local time) the student last performed a DDL operation |
| `ConnectionCount` | `BIGINT` | The total number of times the student has connected to the server |
| `LastConnectonAt` | `TIMESTAMP` | The time (at local time) of the last connection the student made to the server |
