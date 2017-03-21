The `LIMIT` clause is used to limit the data amount returned by the `SELECT` statement and the `OFFSET` clause is used to return rows starting from the next row to the given value.

<table style="width:100%; border-collapse: collapse;" >
<tr>
<th>SQL</th>
<th>SqliteMagic</th>
</tr>
<tr style="background: none">
<td style="padding:0; margin:0; border:none; width:50%;">

```sql


SELECT *
  FROM AUTHOR
 LIMIT 2
OFFSET 1;
```

</td>
<td style="padding:0; margin:0; border:none; width:50%;">

```java
import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;

List<Author> authors = Select
        .from(AUTHOR)
        .limit(2)
        .offset(1)
        .execute();
```

</td>
</tr>
</table>

See Next
----------

* [The`SELECT` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-SELECT-Clause)
* [The `FROM` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-FROM-Clause)
* [The `JOIN` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-JOIN-Clause)
* [The `WHERE` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-WHERE-Clause)
* [The `GROUP BY` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-GROUP-BY-Clause)
* [The `HAVING` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-HAVING-Clause)
* [The `ORDER BY` Clause](https://github.com/SiimKinks/sqlitemagic/wiki/The-ORDER-BY-Clause)
* [Generated Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Generated-Tables)
* [Aliased Tables](https://github.com/SiimKinks/sqlitemagic/wiki/Aliased-Tables)
* [Nested Selects](https://github.com/SiimKinks/sqlitemagic/wiki/Nested-Selects)
* [Column Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Column-Expressions)
* [Conditional Expressions](https://github.com/SiimKinks/sqlitemagic/wiki/Conditional-Expressions)