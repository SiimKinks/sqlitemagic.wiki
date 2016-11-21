Without defining `columns` or `column` clause in query builder, all columns will be selected and parsed. SqliteMagic also supports selecting only specific columns from tables and single column queries.

**Multiple Columns**

By defining `columns` clause only provided columns will be selected and parsed. It is important to note here that if table contract says that column is non-null (with `@NonNull` annotation) and this column is not selected `SQLException` will be thrown.

**Database schema**

```java
@Table(persistAll = true)
public final class Author {
  @NonNull
  String firstName;
  @NonNull
  String lastName;
}

@Table(persistAll = true)
public final class Book {
  @NonNull
  String title;
  @Nullable
  String subTitle;
  @NonNull
  Author author;
  @Nullable
  Author coAuthor;
}
```

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">






   SELECT BOOK.TITLE,
          BOOK.AUTHOR,
          AUTHOR.*
     FROM BOOK
LEFT JOIN AUTHOR
          ON BOOK.AUTHOR=AUTHOR._ID;

      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.BookTable.BOOK;
import static com.siimkinks.sqlitemagic.AuthorTable.AUTHOR;

// only book title and full Author object are filled
List&lt;Book&gt;books = Select
    .columns(BOOK.TITLE,
             BOOK.AUTHOR,
             AUTHOR.all())
    .from(BOOK)
    .queryDeep()
    .execute();

</code></pre>
    </td>
  </tr>
</table>

```java
// throws SQLException since Author last name is not nullable,
// but is not selected
List<Book>books = Select
        .columns(BOOK.TITLE, BOOK.AUTHOR, AUTHOR.FIRST_NAME)
        .from(BOOK)
        .queryDeep()
        .execute();
```

**Single Column**

By defining `column` clause only the defined column will be selected and parsed. The resulting object is of same type as the column defined in the table object.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">



SELECT BOOK.TITLE
  FROM BOOK
 WHERE BOOK.TITLE LIKE '%Foo%' 
       AND BOOK.PAGES > 200;



SELECT BOOK.PAGES
  FROM BOOK;


      </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.siimkinks.sqlitemagic.BookTable.BOOK;

List&lt;String&gt; bookTitles = Select
    .column(BOOK.TITLE)
    .from(BOOK)
    .where(BOOK.TITLE.like("%Foo%")
            .and(BOOK.PAGES.greaterThan(200)))
    .execute();

Integer firstBookPages = Select
    .column(BOOK.PAGES)
    .from(BOOK)
    .takeFirst()
    .execute();


</code></pre>
    </td>
  </tr>
</table>

See Next
--------

* [Take First](https://github.com/SiimKinks/sqlitemagic/wiki/Take-First)
* [Count](https://github.com/SiimKinks/sqlitemagic/wiki/Count)
* [To Cursor](https://github.com/SiimKinks/sqlitemagic/wiki/To-Cursor)
* [Query Compiling](https://github.com/SiimKinks/sqlitemagic/wiki/Query-Compiling)
* [Automatic SQL Perfecting](https://github.com/SiimKinks/sqlitemagic/wiki/Automatic-SQL-Perfecting)
* [Deep vs Shallow](https://github.com/SiimKinks/sqlitemagic/wiki/Deep-vs-Shallow)
* [Raw Query](https://github.com/SiimKinks/sqlitemagic/wiki/Raw-Query)
* [SQL Building](https://github.com/SiimKinks/sqlitemagic/wiki/SQL-Building)