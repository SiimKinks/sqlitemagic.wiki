Each generated table instance can be given an alias. Aliased tables can then be used in SQL building as usual:

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">







   SELECT *
     FROM BOOK AS 'b'
LEFT JOIN AUHTOR AS 'a'
          ON a.ID = b.AUTHOR
    WHERE a.LAST_NAME = 'Foo'
          AND b.TITLE LIKE '%Foo%'
 ORDER BY b.TITLE ASC;
      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.BookTable.BOOK;

BookTable b = BOOK.as("b");
AuthorTable a = AUTHOR.as("a");

List&lt;Book&gt; books = Select
    .from(b)
    .leftJoin(a.on(a.ID.is(b.AUTHOR)))
    .where(a.LAST_NAME.is("Foo")
        .and(b.TITLE.like("%Foo%")))
    .orderBy(b.TITLE.asc())
    .execute();


      </code></pre>
    </td>
  </tr>
</table>

As seen in the example above, calling `as(String)` on the generated table instance returns an object of the same type as the table. This means that the resulting object can be used to dereference columns from the aliased table. This is quite powerful in terms of having your Java compiler check the syntax of your SQL statements. If you remove a column from a table, dereferencing that column from that table alias will cause compilation errors.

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
* [Nested Selects](https://github.com/SiimKinks/sqlitemagic/wiki/Nested-Selects)
* [Column Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Column-Expressions)
* [Conditional Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Conditional-Expressions)