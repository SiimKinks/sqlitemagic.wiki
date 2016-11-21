Generally, there are two ways to update database records. Either call generated methods directly on objects or use `UPDATE` statement builder.

SqliteMagic generates the following builder methods on `@Table` annotated classes:

* **`update()`** Builder for updating object in database using `UPDATE` SQLite statement. Execution methods produce `boolean` result indicating the success of the operation.
    * `conflictAlgorithm(@ConflictAlgorithm int)` Builder method for defining a conflict algorithm for operation.
    * `usingConnection(DbConnection)` Define which database connection to use for executing this operation. Whithout defining it SqliteMagic uses the default connection.

* **`update(Iterable<T>)`** Static builder for updating multiple objects in database insfide a transaction using `UPDATE` SQLite statement. Execution methods produce `boolean` result indicating the success of the operation.
    * `usingConnection(DbConnection)` Define which database connection to use for executing this operation. Whithout defining it SqliteMagic uses the default connection.

**Important!** Generated methods are starting points to building database operations. Each builder contains several operation options and must end with an "executive" method - either `execute()` for synchronous execution or `observe()` for starting point into reactive world.

Example:

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>Synchronous</th>
    <th>RxJava</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">Author author = new Author(
        73, "Foo", "Bar");

boolean success = author
    .update()
    .execute();
    
// Bulk operation
success = Author
    .update(someAuthors)
    .execute();
</code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">Author author = new Author(
        73, "Foo", "Bar");

Single&lt;Boolean&gt; update = author
    .update()
    .observe();
    
// Bulk operation
Single&lt;Boolean&gt; bulkUpdate = Author
    .update(someAuthors)
    .observe();</code></pre>
    </td>
  </tr>
</table>

**Update Statement Builder**

Other option to update database is to use the `UPDATE` statement builder. The `UPDATE` statement is used to modify one or several pre-existing records in a database table. `UPDATE` statements are only possible on single table. 

`UPDATE` statement builder starts with any static method on `com.siimkinks.sqlitemagic.Update` object and must end with an "executive" method - either `execute()` for synchronous execution or `observe()` for starting point into the reactive world.

The builder API is typesafe and follows SQL very closely. `UPDATE` statement builder has a guiding builder API, meaning that it is impossible to call methods in the wrong order.

Example:

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">



UPDATE AUTHOR
   SET FIRST_NAME = 'Foo',
       LAST_NAME = 'Bar'
 WHERE ID = 42;
      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;

int updatedRowCount = Update
        .table(AUTHOR)
        .set(AUTHOR.FIRST_NAME, "Foo")
        .set(AUTHOR.LAST_NAME, "Bar")
        .where(AUTHOR.ID.is(42L))
        .execute();

</code></pre>
    </td>
  </tr>
</table>

SQLite also allows using scalar subselect in `UPDATE` statements:

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">





UPDATE AUTHOR
   SET FIRST_NAME = (
         SELECT FIRST_NAME
         FROM USER
         WHERE USER.ID = AUTHOR.ID
       )
 WHERE ID = 42;
      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.UserTable.USER;

int updatedRowCount = Update
        .table(AUTHOR)
        .set(AUTHOR.FIRST_NAME,
            Select
            .column(USER.FIRST_NAME)
            .from(USER)
            .where(USER.ID.is(AUTHOR.ID)
        )
        .where(AUTHOR.ID.is(42L))
        .execute();

</code></pre>
    </td>
  </tr>
</table>

See next
----------

* [**Saving**](https://github.com/SiimKinks/sqlitemagic/wiki/Saving)
* [**Deleting**](https://github.com/SiimKinks/sqlitemagic/wiki/Deleting)
* [**Transactions**](https://github.com/SiimKinks/sqlitemagic/wiki/Transactions)