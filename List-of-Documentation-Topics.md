# Development notes

Add a tilde (~) text to each topic that is in progress, and add a check mark (✓) next to each completed topic. Link the symbol to the page or documentation file that covers the topic. When linking to a wiki page, the following syntax can be used to link to a page within same Wiki:

`[[Topics|List of Documentation Topics]]`

Appears as: [[Topics|List of Documentation Topics]]

A check mark (✓) against a topic only means it is completed enough for others to read and improve content. Any user is permitted to edit a "completed topic" as long edits are quickly reflected in the Wiki system. It is recommended that users edit these topics directly online because it is important these topics be readily available for editing to all without having to resolve complex merge conflicts.

Generally, only first and second level bullets warrant their own pages. Most third level bullets will likely work best as sections within a page (with appropriate headings), though some just give guidance to the writer. Finally, this list is not necessarily prescriptive, so the final pages will certainly still vary from what is initially listed here.

# Topics
* Application overview
  * [[Introduction to ClassDB|Introduction-to-ClassDB]] ✓
    * What is it? Why use it?
    * Supported DBMSs, OSs
    * Quick guide for advanced users
  * [[Roles]] ✓
    * Needs and permissions for each role
    * Student
    * Instructor
    * DBManager
  * [[Limitations on student users|Student Limitations]] ✓
    * \# Connections
    * Query timeout
    * Choosing meaningful values for each
  * [[Schemas]] ✓
    * User-specific schemas
      * How each user gets their own schema with ownership of that schema
    * Student-specific schema
      * How instructors can read contents of any student schema

* [[Setup|Setup]] ✓ @srrollo
  * Pre-requisites
    * Fully owned instance
    * How to enable remote connections (if usable docs do not exist)
  * Required components
    * prepareClassServer
    * createClassDB
    * prepareClassDB
  * Optional components
    * prepareUserLogging
    * metaFunctions
  * Recommended minimum
    * Required components and meta functions
  * Scripts to run and their order
    * Include createClassDB
  * Verifying installation
  * Removing ClassDB

* ~~Scripts~~ (@srrollo - I think the setup page may cover this well enough)
  * ~~For each script:~~
    * ~~What it does~~
    * ~~How and when to use it~~
    * ~~Expected user privileges~~
    * ~~Other pre-requisites~~

* Common tasks
  * Note: For each task, say what privilege or role is required
    * In general, an Instructor or DBManager should be able to perform every task
  * [[Adding Users]] ✓
  * [[Removing Users]] ✓
  * [[Viewing Registered Users]] ~ @afig
  * ~~Adding/dropping instructor(s) ✓~~
  * ~~Adding/dropping students|Adding and Removing Users ✓~~
  * ~~Adding/dropping dbmanagers|Adding and Removing Users ✓~~
    * Add a note that dbmanagers are not required - (mentioned [[elsewhere|Roles]])
  * Changing own password
  * Setting default connection limit and query timeout
    * Presently requires editing prepareClassDB
  * [[Listing and describing tables| Listing and Describing Tables]] ✓ @srrollo
    * Compare with using info schema or catalog
    * Compare with \\d in psql
  * [[Using information in LastDDL columns|User Logging]] ✓ @srrollo
  * [[Importing server log and examining connection stats|User Logging]] ✓ @srrollo

* Troubleshooting
  * Likely issues and fixes
    * Kinds of trouble: Server, DB, roles, users, connections, logs
  * Resetting passwords
  * Changing connection limit and query time out
    * For now: show queries
      * Does Instructor have enough privilege
  * [[Listing user connections|Managing User Connections]] ✓ @srrollo
    * Include limitations when ClassDB is created as a non-superuser
  * [[Killing connections|Managing User Connections]] ✓ @srrollo
    * Add note to consider increasing the \# connections if necessary
  * [[Managing log files|Managing Log Files]] ✓ @srrollo
    * Estimated log-size
      * Per connection per user?
    * Monitoring disk space usage of logs?

* Other
  * Release notes
  * File list
  * Packaged releases
  * Team: Mention DASSL and names of people involved
  * Acknowledgment: Policies of GitHub, ZenHub, and other orgs that let us use software for free

# Credit
This list of topics was the result of a compilation of separate lists by three contributors to the project (Andrew Figueroa [@afig](https://github.com/afig), Steven Rollo [@srrollo](https://github.com/srrollo), and Sean Murthy [@smurthys](https://github.com/smurthys)), with the final list compilation performed by Sean Murthy.
