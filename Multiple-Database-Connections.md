By default, all database operations and queries are run on the default database connection initilized with the `SqliteMagic.init(Application)` call (or `SqliteMagic.setup(Application).[..].init()` builder).
SqliteMagic also supports multiple connections to differently named databases (with the same schema).

To open a new database connection use the `setup(Application)` connection builder:

```java
DbConnection newConnection = SqliteMagic
    .setup(applicationContext)
    .withName("db_nr_2.db")
    .openNewConnection();
```

This call creates a new database and its schema with name "db_nr_2.db" if needed, executes any migrations if needed and returns connection object.

To execute operations or queries on the opened connection just call `usingConnection(DbConnection)` on any of the operation builders:

```java
long id = author
    .insert()
    .usingConnection(dbConnection)
    .execute();
    
List<Author> authors = Select
    .from(AUTHOR)
    .usingConnection(dbConnection)
    .execute();
```