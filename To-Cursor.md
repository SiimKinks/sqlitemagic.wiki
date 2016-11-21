To get a raw `android.database.Cursor` for query, just call `toCursor` on the query builder API. Then one can either parse each row manually or call `getFromCurrentPosition(Cursor)` which parses current cursor position according to defined query.

```java
import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;

CompiledCursorSelect<Author, SelectN> compiledQuery = Select
        .from(AUTHOR)
        .toCursor();

Cursor cursor = null;
try {
  cursor = compiledQuery.execute();
  while (cursor.moveToNext()) {
    // parse result manually or 
    Author currentPosAuthor = cursorSelect.getFromCurrentPosition(cursor);
  }
} finally {
  // always close the cursor!
  if (cursor != null) {
    cursor.close();
  }
}

// or using try-with-resources
try (Cursor cursor = cursorSelect.execute()) {
  while (cursor.moveToNext()) {
    // parse result manually or 
    Author currentPosAuthor = cursorSelect.getFromCurrentPosition(cursor);
  }
}

```

See Next
--------

* [Querying Specific Columns](https://github.com/SiimKinks/sqlitemagic/wiki/Querying-Specific-Columns)
* [Take First](https://github.com/SiimKinks/sqlitemagic/wiki/Take-First)
* [Count](https://github.com/SiimKinks/sqlitemagic/wiki/Count)
* [Query Compiling](https://github.com/SiimKinks/sqlitemagic/wiki/Query-Compiling)
* [Automatic SQL Perfecting](https://github.com/SiimKinks/sqlitemagic/wiki/Automatic-SQL-Perfecting)
* [Deep vs Shallow](https://github.com/SiimKinks/sqlitemagic/wiki/Deep-vs-Shallow)
* [Raw Query](https://github.com/SiimKinks/sqlitemagic/wiki/Raw-Query)
* [SQL Building](https://github.com/SiimKinks/sqlitemagic/wiki/SQL-Building)