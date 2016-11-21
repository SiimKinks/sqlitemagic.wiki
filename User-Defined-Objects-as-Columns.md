User Defined Objects as Columns
====================

SqliteMagic supports user defined objects as column (or "complex column") without any hustle, complications or special configuration. Just define complex column as normal column and thats it.

_Prerequisite for defining complex column is that both parent and child object are included in the database schema with both having `@Table` annotation._

Example:

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>POJO</th>
    <th>Result in SQL</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">@Table(persistAll = true)
public class Author {
  
  String firstName;
  
  String lastName;
  
  ...
}

@Table(persistAll = true)
public class Book {
  
  String title;
  
  Author author;
  
  ...
}
</code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="sql"><code class="language-sql">
CREATE TABLE IF NOT EXISTS author (
  _id        INTEGER PRIMARY KEY AUTOINCREMENT,
  first_name TEXT,
  last_name  TEXT
);





CREATE TABLE IF NOT EXISTS book (
  _id        INTEGER PRIMARY KEY AUTOINCREMENT,
  title      TEXT,
  author     INTEGER
);


      </code></pre>
    </td>
  </tr>
</table>

Internally referenced table id is saved in parent table (as seen in example: `author INTEGER`). Note that there is no foreign key constraint - there is no real need for it and in that way we can keep things simple (e.g. in migrations).

#### Complex Objects Handling During Persisting

By default when parent object is persisted (in example above its Book object), its complex column are also persisted. In that case the whole operation is wrapped in transaction internally (source code can be viewed in the generated code).


<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>Java</th>
    <th>Result in Database</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">
Author author = new Author("Foo", "Bar");
Book book = new Book("The Bar Life", author);

long id = book
    .persist()
    .execute();







</code></pre>
    </td>
     <td>
     Author:
       <table style="width:100%; border-collapse: collapse;">
        <tr>
          <th>_id</th>
          <th>first_name</th>
          <th>last_name</th>
        </tr>
        <tr>
          <td colspan="3" align="center" >...</td>
        </tr>
        <tr>
          <td>73</td>
          <td>Foo</td>
          <td>Bar</td>
        </tr>
       </table>
       <br>
       Book:
       <table style="width:100%; border-collapse: collapse;">
        <tr>
          <th>_id</th>
          <th>title</th>
          <th>author</th>
        </tr>
        <tr>
          <td colspan="3" align="center" >...</td>
        </tr>
        <tr>
          <td>42</td>
          <td>The Bar Life</td>
          <td>73</td>
        </tr>
       </table>
     </td>
  </tr>
</table>

If above mentioned functionality is not requested annotate column with `@Column(handleRecursively = false)` annotation. In that case only referenced table id is persisted.

```java
@Table(persistAll = true)
public class Book {
  
  String title;
  
  @Column(handleRecursively = false)
  Author author;
  
  ...
}

Author author = new Author("Foo", "Bar");
Book book = new Book("The Bar Life", author);

// no changes to Author table here
long id = book
    .persist()
    .execute();
```

#### ON DELETE CASCADE

If `ON DELETE CASCADE` constraint is needed annotate complex column with annotation `@Column(onDeleteCascade = true)`.
_The default value is false._

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>POJO</th>
    <th>Result in SQL</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">@Table(persistAll = true)
public class Book {
  
  String title;
  
  @Column(onDeleteCascade = true)
  Author author;
  
  ...
}
</code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">

CREATE TABLE IF NOT EXISTS book (
  _id        INTEGER PRIMARY KEY AUTOINCREMENT,
  title      TEXT,
  author     INTEGER REFERENCES author(_id) ON DELETE CASCADE
);


      </code></pre>
    </td>
  </tr>
</table>
