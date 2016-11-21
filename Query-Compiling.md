Each query can be compiled using the `compile()` builder method. During compilation final form of SQL is built plus SQL args, observed tables and other metadata is collected. The resulting object is an immutable representation of the defined query. Thanks to its immutability, compiled query object can be shared across threads and executed without any side effects.

```java
import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;

CompiledSelect<Author, SelectN> compiledSelect = Select
    .from(AUTHOR)
    .where(AUTHOR.LAST_NAME.like("%Foo%")
    .compile();
```

See Next
--------

* [Querying Specific Columns](https://github.com/SiimKinks/sqlitemagic/wiki/Querying-Specific-Columns)
* [Take First](https://github.com/SiimKinks/sqlitemagic/wiki/Take-First)
* [Count](https://github.com/SiimKinks/sqlitemagic/wiki/Count)
* [To Cursor](https://github.com/SiimKinks/sqlitemagic/wiki/To-Cursor)
* [Automatic SQL Perfecting](https://github.com/SiimKinks/sqlitemagic/wiki/Automatic-SQL-Perfecting)
* [Deep vs Shallow](https://github.com/SiimKinks/sqlitemagic/wiki/Deep-vs-Shallow)
* [Raw Query](https://github.com/SiimKinks/sqlitemagic/wiki/Raw-Query)
* [SQL Building](https://github.com/SiimKinks/sqlitemagic/wiki/SQL-Building)