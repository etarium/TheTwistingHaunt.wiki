# Introduction
## Conceptualization
TheTwistingHaunt opted to use a remote database due to an initial idea that would allow multiple users to connect and interact with the server, allowing for a more Massive-Multiplayer Online (MMO) capability. This idea, although not completely scrapped, has faced substantial resistance in the form of resource availability and reliability. Currently the application utilizes a remote server hosted by AWS to hold all information necessary to load and run instances of the game, however the game and all objects are executed on a local machine.
# Implementation
## BLOB Types
When planning the most efficient way to store and use data from the database, the decision was to emulate the idea of a BLOB-store. Rather than storing entire Java objects within the database, we opted instead to store the parameters necessary for game objects to be created, and then allow the application to the build the objects itself based on the results from queries.
## Security
The system does not validate a security certificate upon connection, however it does utilize an SSL encryption when sending credentials to AWS. The credentials that are used to access AWS from the application are strictly Read-Only. The queries are also executed via PreparedStatements. Beyond the end-user never directly querying the database themselves, we also performed pen-testing from the UI to attempt to access the database and were satisfied with the results.
# Refactoring
## Relational Database
The initial build of the database was a MySQL database. This occurred due to both familiarity and time constraints, as the project was initially conceptualized as a school project. The database had a few iterations with some poor design decisions made regarding how to store arrays of NPCs for encounters and items within inventory, which were refactored early on to a more appropriately reflect One-to-Many relationships within MySQL. This alone reduced query times from 7 seconds per "Cell" to .4 seconds, a 17.5x increase in read speed.

## Document-Store
Using a relational database, it was found that the query speeds were substantially slower than using a document-store database. Since our database is not written to by the user, a database optimized for read queries became a natural choice to make. MongoDB is the new database of choice, due to both its popularity and real-world use, as well as it's usage of BSON documents, allowing for a more streamlined Save/Load state. The only concern with the Document-Store database is that future upgrades to statistics or other specific items for the game will be quite cumbersome to update. Due to this the schema and logistics preparation will take substantially more time than the RDB, to limit the amount of required refactoring in the future.
# Current State
### As of 5-8-18
The current live database is the MySQL database. Refactoring to the Document-Store database has begun and initial drafting of schemas and query plans have begun. A new branch has been created to reflect these changes, and soon the logical code will change.
As it currently exists, the relational database is working without any documented bugs, but has some performance issues due to a handful of redundant data types and multiple method calls and queries necessary to facilitate all of the required information.
# Future State
Ideally, we would like to see the full instances (25-40 cells) loaded within 6 seconds. This would be roughly 2x as fast as it's current state. This may or may not be possible with current AWS configuration.
The database should be able to maintain it's current level of reliability and security.
A more powerful database and server may be worth looking into in the future as needs grow.
A fully implemented Document-Store system will replace the current RDBMS.