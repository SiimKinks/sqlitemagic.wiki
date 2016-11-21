By default queries return parsed list of objects. For querying single parsed object, there is a `takeFirst()` method on the query builder API. By defining `takeFirst()`, during query compilation phase, `LIMIT 1` clause will be added, if needed and only the first result row will be parsed.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">



SELECT *
  FROM author
 LIMIT 1;

      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;

Author firstAuthor = Select
    .from(AUTHOR)
    .takeFirst()
    .execute();

      </code></pre>
    </td>
  </tr>
</table>

See Next
--------

* [Querying Specific Columns](https://github.com/SiimKinks/sqlitemagic/wiki/Querying-Specific-Columns)
* [Count](https://github.com/SiimKinks/sqlitemagic/wiki/Count)
* [To Cursor](https://github.com/SiimKinks/sqlitemagic/wiki/To-Cursor)
* [Query Compiling](https://github.com/SiimKinks/sqlitemagic/wiki/Query-Compiling)
* [Automatic SQL Perfecting](https://github.com/SiimKinks/sqlitemagic/wiki/Automatic-SQL-Perfecting)
* [Deep vs Shallow](https://github.com/SiimKinks/sqlitemagic/wiki/Deep-vs-Shallow)
* [Raw Query](https://github.com/SiimKinks/sqlitemagic/wiki/Raw-Query)
* [SQL Building](https://github.com/SiimKinks/sqlitemagic/wiki/SQL-Building)