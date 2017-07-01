# Introduction
This document provides a high-level introduction to ClassDB.

## Overview
ClassDB is an open-source database application to help instructors provide students an environment to independently experiment with relational data. With ClassDB, each student gets their own space (think schema) with all rights to that space. The instructor is able to read from any student's space, but no student has access to another student's space. Further, the instructor can create additional common spaces with selected rights for students.

ClassDB currently requires a "fully owned instance" of Postgres to function correctly. We define "fully owned instance" as one which you have full control over the host server. This includes Postgres instances running on a local machine, a local virtual machine, or a virtual machine instance in a cloud service such as Amazon EC2 or Azure VM. ClassDB does not support platform as a service (PaaS) instances, such as Amazon RDS or Azure Database for PostgreSQL.

Additionally, the Postgres instance must be configured to accept connections from external clients. Depending on the distribution used, the instance may already be pre-configured to accept external connections. For example, the BigSQL distribution accepts connections from authorized database users connecting with remote clients. If the instance is not configured to accept incoming connections, refer to the [Postgres documentation](https://www.postgresql.org/docs/9.6/static/auth-pg-hba-conf.html) on how to allow connections from remote clients.

## Goals
ClassDB is developed with the following goals:
1. 
2. 
3. 
4. 

 
## Benefits
Runs completely inside the DBMS. No additional tools to install to use. Uses only SQL. Open-source

## Requirements
ClassDB runs in an instance of PostgreSQL (Postgres). It has been primarily tested in Postgres instances created using the [BigSQL Postgres 9.6.3 distribution](https://www.bigsql.org/) on Windows 10 and Ubuntu Server 16.04, but it should run in any Postgres instance as long as the Postgres instance is "fully owned". See the documentation on setup for details.

## Installation
To install ClassDB, the script for each of the components must be executed. To do this, connect to your Postgres instance using the credentials
of an account that has sufficient permissions to install the desired components. To reiterate, ```CREATEROLE``` and ```CREATEDB``` are required
to install the required components. ```superuser``` is required only to install ```prepareUserLogging.sql```. The components installed perform exactly the same, regardless of the account used for installation, as long as that account meets the permissions requirements.

Once your are connected to your instance, the scripts must be run in the following order ([R] denotes required, [O] denotes optional):

---
introduction.md - ClassDB Documentation

Sean Murthy  
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.  
Licensed to others under CC 4.0 BY-SA-NC: https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.