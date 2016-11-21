The `SELECT` clause is the starting point to query builder API.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">



SELECT BOOK.ID, BOOK.TITLE
SELECT BOOK.ID, upper(BOOK.TITLE)
      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.BookTable.BOOK;
import static com.siimkinks.sqlitemagic.Select.upper;

Columns columns1 = Select.column(BOOK.ID, BOOK.TITLE);
Columns columns2 = Select.column(BOOK.ID, upper(BOOK.TITLE));

      </code></pre>
    </td>
  </tr>
</table>

### The `SELECT DISTINCT` Clause

The `distinct` method can be used to define a `DISTINCT` keyword. In the resulting query duplicate rows are moved from the set of result rows. For the purposes of detecting duplicate rows, two NULL values are considered to be equal.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">


SELECT DISTINCT BOOK.TITLE
SELECT DISTINCT BOOK.TITLE, BOOK.SUB_TITLE
SELECT DISTINCT *

      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.BookTable.BOOK;

SingleColumn&lt;String&gt; column = Select.distinct(BOOK.TITLE);
Columns columns1 = Select.distinct(BOOK.TITLE, BOOK.SUB_TITLE);
Columns columns2 = Select.distinct();

      </code></pre>
    </td>
  </tr>
</table>

See Next
--------

* [The `FROM` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-FROM-Clause)
* [The `JOIN` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-JOIN-Clause)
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