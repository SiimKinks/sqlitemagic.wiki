The `LIMIT` clause is used to limit the data amount returned by the `SELECT` statement and the `OFFSET` clause is used to return rows starting from the next row to the given value.

<table style="width:100%; border-collapse: collapse;" >
  <tr>
    <th>SQL</th>
    <th>SqliteMagic</th>
  </tr>
  <tr style="background: none">
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="SQL"><code class="language-sql">


   SELECT *
     FROM AUTHOR
    LIMIT 2
   OFFSET 1;
 </code></pre>
    </td>
    <td style="padding:0; margin:0; border:none; width:50%;">
      <pre lang="java"><code class="language-java">import static com.sample.app.AuthorTable.AUTHOR;

List&lt;Author&gt; authors = Select
        .from(AUTHOR)
        .limit(2)
        .offset(1)
        .execute();
</code></pre>
    </td>
  </tr>
</table>