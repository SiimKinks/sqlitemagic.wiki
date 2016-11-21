Object Transformers
=========

For persisting third party objects and objects that do not need their own table, SqliteMagic defines object transformers.
Object transformer transforms unsupported Java data type into some primitively supported data type.

Example scenario:

`java.util.Date` is a third party non-primite data type. By using object transformer we can translate this type into supported `java.lang.Long` type which then by the system is translated into SQLite `INTEGER` type in the database.

In order to define a type converter just annotate some class with `@Transformer` annotation and define 2 _static_ methods with annotations `@ObjectToDbValue` which transforms transformable object into supported type and `@DbValueToObject` which does the opposite. Method names can be anything.

Thats it - the annotation processor can take it from there.

Example:

```java
@Transformer
public final class DateTransformer {
  @ObjectToDbValue
  public static Long objectToDbValue(Date javaObject) {
    return javaObject == null ? null : javaObject.getTime();
  }

  @DbValueToObject
  public static Date dbValueToObject(Long dbObject) {
    return dbObject == null ? null : new Date(dbObject);
  }
}
```

Type converter can be either a separate class or inside some other class, have any other methods, etc. The main requirement is that the wrapping class must have `@Transformer` annotation and 2 _static_ methods with the appropriate annotations. Also there can only be one transformer for each type and there can only be one pair of transform methods inside one class.

### Predefined Object Transformers

In order to keep the runtime library as light as possible, out of the box comes transformer only for `java.util.Date` (source code in the example above). Also, since SQLite does not support `boolean` types, there is a transformer for `boolean` and `Boolean` objects.