A `SELECT` statement can appear almost anywhere a column can. Apart from many convenience methods accepting `Select` objects directly, a `SELECT` statement can always be transformed into a column object using the `asColumn(String)` method.

Example: Scalar Subquery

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
LEFT JOIN AUHTOR ON AUTHOR.ID = BOOK.AUTHOR
    WHERE BOOK.AUTHOR = (
          SELECT AUTHOR.ID
            FROM AUTHOR
           WHERE AUTHOR.LAST_NAME = 'Foo')
      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.BookTable.BOOK;

List&lt;Book&gt; books = Select
    .from(BOOK)
    .leftJoin(AUTHOR.on(AUTHOR.ID.is(BOOK.AUTHOR)))
    .where(BOOK.AUTHOR.is(Select
            .column(AUTHOR.ID)
            .from(AUTHOR)
            .where(AUTHOR.LAST_NAME.is("Foo"))))
        .execute();
      </code></pre>
    </td>
  </tr>
</table>

Example: Correlated subquery

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">






   SELECT AUTHOR.LAST_NAME, (
          SELECT COUNT(*)
            FROM BOOK
           WHERE BOOK.AUTHOR = AUTHOR.ID)
              AS books
     FROM AUTHOR

      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.BookTable.BOOK;
import static com.siimkinks.sqlitemagic.Select.count;

CompiledSelect compiledSelect = Select
    .columns(AUTHOR.NAME, Select
            .column(count())
            .from(BOOK)
            .where(BOOK.AUTHOR.is(AUTHOR.ID))
            .asColumn("books"))
    .from(AUTHOR)
    .compile();
      </code></pre>
    </td>
  </tr>
</table>
_Query created above can be used to define a [SQL view](https://github.com/SiimKinks/sqlitemagic/wiki/Views), for example._

For more detailed information about subqueries see [SQLite documentation](https://www.sqlite.org/lang_expr.html#subq).

See Next
----------

* [The`SELECT` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-SELECT-Clause)
* [The `FROM` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-FROM-Clause)
* [The `JOIN` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-JOIN-Clause)
* [The `WHERE` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-WHERE-Clause)
* [The `GROUP BY` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-GROUP-BY-Clause)
* [The `HAVING` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-HAVING-Clause)
* [The `ORDER BY` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-ORDER-BY-Clause)
* [The `LIMIT .. OFFSET` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-LIMIT-..-OFFSET-Clause)
* [Generated Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Generated-Tables)
* [Aliased Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Aliased-Tables)
* [Column Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Column-Expressions)
* [Conditional Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Conditional-Expressions)