SqliteMagic ships with its own DSL (or	Domain Specific Language) that emulates SQL in Java (inspired by [JOOQ](http://www.jooq.org/)). The goal of the query API is to be as intuitive, as if using SQL directly.
`SELECT` statement builder has a guiding builder API, meaning that it is impossible to call methods in the wrong order.

A more or less complete example of the "standard" SQL syntax is provided by a query like this:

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
          ON AUTHOR.ID = BOOK.AUTHOR
    WHERE BOOK.TITLE LIKE '%Foo%' 
          AND BOOK.PAGES > 200
 GROUP BY AUTHOR.FIRST_NAME,
          AUTHOR.LAST_NAME
   HAVING COUNT(*) > 42
 ORDER BY AUTHOR.LAST_NAME ASC
    LIMIT 2
   OFFSET 1;

 </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;
import static com.siimkinks.sqlitemagic.BookTable.BOOK;
import static com.siimkinks.sqlitemagic.Select.OrderingTerm.by;
import static com.siimkinks.sqlitemagic.Select.count;

List&lt;Book&gt; books = Select
  .from(BOOK)
  .leftJoin(AUTHOR
          .on(AUTHOR.ID.is(BOOK.AUTHOR)))
  .where(BOOK.TITLE.like("%Foo%")
          .and(BOOK.PAGES.greaterThan(200)))
  .groupBy(AUTHOR.FIRST_NAME,
           AUTHOR.LAST_NAME)
  .having(count().greaterThan(4L))
  .orderBy(AUTHOR.LAST_NAME.asc())
  .limit(2)
  .offset(1)
  .execute();


</code></pre>
    </td>
  </tr>
</table>

`SELECT` statement builder starts with any static method on `com.siimkinks.sqlitemagic.Select` object and must end with an "executive" method - either `execute()` for synchronous execution; `observe()` for starting point into the reactive world; or `compile()` method for later use.

See Next
--------

* [Query Compiling](https://github.com/SiimKinks/sqlitemagic/wiki/Query-Compiling)
* [Automatic SQL Perfecting](https://github.com/SiimKinks/sqlitemagic/wiki/Automatic-SQL-Perfecting)
* [Take First](https://github.com/SiimKinks/sqlitemagic/wiki/Take-First)
* [Count](https://github.com/SiimKinks/sqlitemagic/wiki/Count)
* [To Cursor](https://github.com/SiimKinks/sqlitemagic/wiki/To-Cursor)
* [Deep vs Shallow](https://github.com/SiimKinks/sqlitemagic/wiki/Deep-vs-Shallow)
* [Querying Specific Columns](https://github.com/SiimKinks/sqlitemagic/wiki/Querying-Specific-Columns)
* [Raw Query](https://github.com/SiimKinks/sqlitemagic/wiki/Raw-Query)
* [SQL Building](https://github.com/SiimKinks/sqlitemagic/wiki/SQL-Building)