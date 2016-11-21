SqliteMagic has built-in support for [AutoValue](https://github.com/google/auto/tree/master/value) immutable objects.
AutoValue objects are treated the same way as POJOs with the key difference where annotations must be added to methods instead of fields.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>AutoValue</th>
    <th>Result in SQL</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">@Table(persistAll = true)
@AutoValue
public abstract class Author {

  @Id(autoIncrement = false)
  public abstract long id();
  
  public abstract String firstName();
  
  public abstract String lastName();
  
  ...
}

@Table(persistAll = true)
@AutoValue
public abstract class Book {

  @Id(autoIncrement = false)
  public abstract long id();
  
  public abstract String title();
  
  public abstract Author author();
  
  ...
}
</code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="sql"><code class="language-sql">



CREATE TABLE IF NOT EXISTS author (
  id         INTEGER PRIMARY KEY,
  first_name TEXT,
  last_name  TEXT
);










CREATE TABLE IF NOT EXISTS book (
  id         INTEGER PRIMARY KEY,
  title      TEXT,
  author     INTEGER
);


      </code></pre>
    </td>
  </tr>
</table>

_Every AutoValue object must have one `long` or `Long` type returning method with `@Id` annotation which represents the primary key ._

For more detailed information about AutoValue and its usage see [AutoValue Github repository](https://github.com/google/auto/tree/master/value).
