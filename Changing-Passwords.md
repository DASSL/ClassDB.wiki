#Changing Passwords
Postgres provides multiple ways to change a user's password. This document demonstrates a recommended method and explains why it should be used.

## Using psql (Recommended)
The recommended way to change a user's password is through psql's `\password` meta-command. Executing this command causes psql to prompt the user to enter a new password, twice for confirmation. For security purposes, the new password is not displayed while it is being typed in. The user can then keep their current session open after using this password. In the future, they will need to use their new password to connect to a database. 

## Using `ALTER ROLE`
Postgres' `ALTER ROLE` statement can be used to change the password of a user, but this is not recommended for two reasons. First, this method requires that the user execute a query containing their password in plain text. In a command-line client like psql, their plain text password will be kept in the command history. Second, Postgres stores the full text of executed queries, at least temporarily. For example, the `pg_stat_activity` system view shows the full text of the last query sent by each connection. Therefore, when using an `ALTER ROLE` statement with their password, it will be stored in plain text for some time.

ClassDB does use `ALTER ROLE` internally to reset user passwords, however this is only intended to set a temporary password that the user will change as soon as possible.

---
Steven Rollo  
Data Science & Systems Lab (DASSL), Western Connecticut State University (WCSU)

(C) 2017- DASSL. ALL RIGHTS RESERVED.
Licensed to others under CC 4.0 BY-SA-NC: https://creativecommons.org/licenses/by-nc-sa/4.0/

PROVIDED AS IS. NO WARRANTIES EXPRESSED OR IMPLIED. USE AT YOUR OWN RISK.