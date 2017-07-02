# Introduction
This document provides a high-level introduction to ClassDB.

## Overview
ClassDB is an open-source database application to help instructors provide students an environment to independently experiment with relational data. With ClassDB, each student gets their own space (think _schema_) with all rights to that space. The instructor is able to read from any student's space, but no student has access to another student's space. Further, the instructor can create additional common spaces with selected rights for students.

ClassDB is designed for use in both introductory courses on data management and upper-level courses in software engineering and other courses where students might program against a database.

## Goals
ClassDB is developed with the following goals:
1. Let instructors easily offer students dedicated spaces to experiment with relational data
2. Permit instructors to read and evaluate student work
3. Allow instructors to delegate certain operations to "database managers"
4. Enable instructors to customize the application 
5. Create an example implementation of a simple, useful, and lightweight database application

ClassDB uses roles, schemas, and access control to achieve Goals 1, 2, and 3. Specifically, it organizes users as [[roles|Roles]], creates a dedicated schema for each user, and uses a combination of role-based and user-based access controls. To meet Goals 4 and 5, ClassDB is made open source, and is reasonably documented both inside and outside the source code.

Specifically related to Goal 5 (To assure overall product quality, and to illustrate the effective use of modern software-engineering tools, ClassDB

(ClassDB is implemented by a team comprised of two undergrad students and a faculty member.)
 
## Benefits
Runs completely inside the DBMS. No additional tools to install to use. Uses only SQL. Open-source

## Requirements
ClassDB runs in an instance of PostgreSQL (Postgres). It has been primarily tested in Postgres instances created using the [BigSQL Postgres 9.6.3 distribution](https://www.bigsql.org/) on Windows 10 and Ubuntu Server 16.04, but it should run in any Postgres instance as long as the Postgres instance is "fully owned". See the documentation on [[setup|Setup]] for details.



---
introduction.md - ClassDB Documentation

Sean Murthy  
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.  
Licensed to others under CC 4.0 BY-SA-NC: https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.