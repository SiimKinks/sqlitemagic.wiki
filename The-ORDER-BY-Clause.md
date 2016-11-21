The `ORDER BY` clause is used to sort the data in ascending or descending order, based on one or more columns or expressions.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">




  SELECT *
    FROM BOOK
ORDER BY BOOK.TITLE DESC;


  SELECT *
    FROM BOOK
ORDER BY lower(BOOK.TITLE) ASC,
         BOOK.SUB_TITLE DESC;
 </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.BookTable.BOOK;
import static com.siimkinks.sqlitemagic.Select.lower;

List&lt;Book&gt; books = Select
    .from(BOOK)
    .orderBy(BOOK.TITLE.desc())
    .execute();

List&lt;Book&gt; otherBooks = Select
    .from(BOOK)
    .orderBy(lower(BOOK.TITLE).asc(),
             BOOK.SUB_TITLE.desc())
    .execute();

</code></pre>
    </td>
  </tr>
</table>

Any SqliteMagic column expression (or annotation processor generated column) can be transformed into an `OrderingTerm` by calling the `asc()` and `desc()` methods.

See Next
----------

* [The`SELECT` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-SELECT-Clause)
* [The `FROM` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-FROM-Clause)
* [The `JOIN` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-JOIN-Clause)
* [The `WHERE` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-WHERE-Clause)
* [The `GROUP BY` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-GROUP-BY-Clause)
* [The `HAVING` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-HAVING-Clause)
* [The `LIMIT .. OFFSET` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-LIMIT-..-OFFSET-Clause)
* [Generated Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Generated-Tables)
* [Aliased Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Aliased-Tables)
* [Nested Selects](https://github.com/SiimKinks/sqlitemagic/wiki/Nested-Selects)
* [Column Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Column-Expressions)
* [Conditional Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Conditional-Expressions)