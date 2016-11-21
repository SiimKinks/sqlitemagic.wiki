Generally, there are two ways to delete database records. Either call generated methods directly on objects or use `DELETE` statement builder.

SqliteMagic generates the following builder methods on `@Table` annotated classes:

* **`delete()`** Builder for deleting object in database using `DELETE` SQLite statement. Execution methods produce `int` result indicating the number of deleted rows.
    * `usingConnection(DbConnection)` Define which database connection to use for executing this operation. Whithout defining it SqliteMagic uses the default connection.

* **`delete(Collection<T>)`** Static builder for deleting multiple objects in database using single `DELETE` SQLite statement. Execution methods produce `int` result indicating the number of deleted rows.
    * Builder options same as `delete()`.

* **`deleteTable()`** Static builder for deleting all table rows using `DELETE` SQLite statement. Execution methods produce `int` result indicating the number of deleted rows.
    * Builder options same as `delete()`.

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

int nrOfDeletedRows = author
    .delete()
    .execute();

// Bulk operations
nrOfDeletedRows = Author
    .deleteTable()
    .execute();

nrOfDeletedRows = Author
    .delete(someAuthors)
    .execute();
</code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">Author author = new Author(
        73, "Foo", "Bar");

Single&lt;Integer&gt; delete = author
    .delete()
    .observe();

// Bulk operations
Single&lt;Integer&gt; deleteTable = Author
    .deleteTable()
    .observe();

Single&lt;Integer&gt; bulkDelete = Author
    .delete(someAuthors)
    .observe();</code></pre>
    </td>
  </tr>
</table>

**Delete Statement Builder**

Other option to delete database records is to use the `DELETE` statement builder. The `DELETE` statement removes records from a database table. `DELETE` statements are only possible on single table.

`DELETE` statement builder starts with any static method on `com.siimkinks.sqlitemagic.Delete` object and must end with an "executive" method - either `execute()` for synchronous execution or `observe()` for starting point into the reactive world.

The builder API is typesafe and follows SQL very closely. `DELETE` statement builder has a guiding builder API, meaning that it is impossible to call methods in the wrong order.

Example:

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="sql"><code class="language-sql">



DELETE FROM AUTHOR
 WHERE ID = 42;
      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.sample.app.AuthorTable.AUTHOR;

int deletedRowCount = Delete
        .from(AUTHOR)
        .where(AUTHOR.ID.is(42L))
        .execute();

</code></pre>
    </td>
  </tr>
</table>

See next
----------

* [**Saving**](https://github.com/SiimKinks/sqlitemagic/wiki/Saving)
* [**Updating**](https://github.com/SiimKinks/sqlitemagic/wiki/Updating)
* [**Transactions**](https://github.com/SiimKinks/sqlitemagic/wiki/Transactions)
