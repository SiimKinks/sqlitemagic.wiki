SqliteMagic supports all SQLite `JOIN` operations:

* "," join (comma join)
* LEFT [OUTER] JOIN
* INNER JOIN
* CROSS JOIN
* NATURAL JOIN
* NATURAL LEFT [OUTER] JOIN
* NATURAL INNER JOIN
* NATURAL CROSS JOIN

All of these JOIN methods can be called after the `from` method.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">




SELECT *
  FROM BOOK, AUTHOR
 </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.BookTable.BOOK;

List&lt;Book&gt; books = Select
        .from(BOOK)
        .join(AUTHOR)
        .execute();

</code></pre>
    </td>
  </tr>
</table>

### The `JOIN ON` Syntax

For specifying the `JOIN .. ON` clause, just call `on` method directly on the annotation processor generated table object.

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
LEFT JOIN AUTHOR
          ON AUTHOR.ID = BOOK.AUTHOR;
 </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.BookTable.BOOK;

List&lt;Book&gt; books = Select
        .from(BOOK)
        .leftJoin(AUTHOR
            .on(AUTHOR.ID.is(BOOK.AUTHOR)))
        .execute();

</code></pre>
    </td>
  </tr>
</table>

### The `JOIN USING` Syntax

For `JOIN .. USING` clause, you supply a set of columns whose names are common to both tables to the left and right of a `JOIN` operation.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">


-- Assuming that both tables contain AUTHOR_ID column
   SELECT *
     FROM BOOK
LEFT JOIN AUTHOR USING (AUTHOR_ID);
 </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.BookTable.BOOK;

List&lt;Book&gt; books = Select
        .from(BOOK)
        .leftJoin(AUTHOR
            .using(AUTHOR.AUTHOR_ID))
        .execute();
</code></pre>
    </td>
  </tr>
</table>

See Next
----------

* [The`SELECT` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-SELECT-Clause)
* [The `FROM` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-FROM-Clause)
* [The `WHERE` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-WHERE-Clause)
* [The `GROUP BY` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-GROUP-BY-Clause)
* [The `HAVING` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-HAVING-Clause)
* [The `ORDER BY` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-ORDER-BY-Clause)
* [The `LIMIT .. OFFSET` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-LIMIT-..-OFFSET-Clause)
* [Generated Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Generated-Tables)
* [Aliased Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Aliased-Tables)
* [Nested Selects](https://github.com/SiimKinks/sqlitemagic/wiki/Nested-Selects)
* [Column Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Column-Expressions)
* [Conditional Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Conditional-Expressions)