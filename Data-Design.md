[ClassDB Home](Home) \| [Table of Contents](Table-of-Contents)

---
# Data Design

_Author: Sean Murthy_

This page provides a brief overview of the conceptual design and the physical design of 
the data ClassDB maintains for (and in) each database in which the ClassDB functionality 
is added.

At a high level, ClassDB maintains some basic data about all [roles](Roles) created 
using its API. It also provides some [views and functions](Frequent-User-Views) over role 
data.

## Conceptual Design

The following figure shows a conceptual design of role data as an ER diagram. Click on the 
image to see a full-size version of the ER diagram.

![ER-Schema-small.png](ER-Schema-small.png)

## Physical Design

ClassDB maintains all data, views, functions, and other objects in a schema named `ClassDB`. 
Within that schema, it maintains role data in a single table named `RoleBase` and defines a 
view called `User` over the `RoleBase` table. ClassDB does not presently support teams and 
thus there is no table or view related to the Team entity shown in the ER diagram.

ClassDB also maintains the tables DDLActivity and ConnectionActivity respectively to track 
DDL operations users perform and connections user create to the server.

***
