The changes to the database layer we are currently working on aim to get us to a more modular architecture.

```
+---------------------------------------------------------------------------------------------------------------------+
| Model                                                                                                               |
|    - The details of Recipe, Equipment, Instruction, etc                                                             |
|    - Knows how to create, copy and modify objects                                                                   |
|    - Asks ObjectStore to store/retrieve objects                                                                     |
|    - No knowledge of inner workings of ObjectStore                                                                  |
+---------------------------------------------------------------------------------------------------------------------+
| ObjectStore                                                                                                         |
|    - Knows how to serialise/deserialise objects to a SQL database                                                   |
|    - Maintains an in-memory cache of objects                                                                        |
|    - No knowledge of which type of DB we're using                                                                   |
|    - No knowledge of credentials, DB file locations, etc                                                            |
|    - No knowledge of inner workings of object model                                                                 |
+---------------------------------------------------------------------------------------------------------------------+
| Database class                                                                                                      |
|    - Presents neutral interface for accessing the database                                                          |
|    - Knows how to connect to different databases (SQLite, PostgreSQL)                                               |
|    - Deals with credentials, file locations, etc                                                                    |
|    - Handles database backups                                                                                       |
|    - No knowledge of DB schema                                                                                      |
|    - No knowledge of object model                                                                                   |
+---------------------------------------------------------------------------------------------------------------------+
```