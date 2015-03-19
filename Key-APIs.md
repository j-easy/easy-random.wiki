## 1. The `Populator` interface

The key API of jPopulator is the `Populator` interface:

```java
public interface Populator {

    /**
     * Populate a java bean instance for the given type.<br/>
     * It is possible to exclude some fields from being populated using the excludeFields param.
     *
     * @param type the type for which a java bean instance will be populated
     * @param excludedFields the name of fields to exclude
     * @param <T> the actual type of the target java bean
     * @return a populated instance of the given type
     */
    <T> T populateBean(final Class<T> type, final String... excludedFields);

    /**
     * Populate a random number of java bean instances for the given type.<br/>
     * It is possible to exclude some fields from being populated using the excludeFields param.
     *
     * @param type the type for which java bean instances will be populated
     * @param excludedFields the name of fields to exclude
     * @param <T> the actual type of the target java bean
     * @return a list of populated instances of the given type
     */
    <T> List<T> populateBeans(final Class<T> type, final String... excludedFields);

    /**
     * Populate a fixed number of java bean instances for the given type.
     * It is possible to exclude some fields from being populated using the excludeFields param.
     *
     * @param type the type for which java bean instances will be populated
     * @param excludedFields the name of fields to exclude
     * @param size the number of instances to populate
     * @param <T> the actual type of the target java bean
     * @return a list of populated instances of the given type
     */
    <T> List<T> populateBeans(final Class<T> type, final int size, final String... excludedFields);

}
```

You can populate a single instance or a random or fixed number of instances of any Java type. jPopulator will introspect your object type hierarchy, generate an instance for each nested bean and populate it with random data.

jPopulator comes with a default implementation of the `Populator` interface that you can create using the `PopulatorBuilder` API :

```java
Populator populator = new PopulatorBuilder().build();
```

**Note:** The type of the object to populate must provide a default constructor and a public setter for each field (so that jPopulator can instantiate it and set random values to its fields). If your object is a [standard java bean](http://en.wikipedia.org/wiki/JavaBeans), default constructor and setters would be already defined in your object.

## 2. Field exclusion

You can exclude some fields from being populated in two ways:

### 2.1 Specifying the list of fields to exclude

All methods of the `Populator` interface allow you to specify the list of fields to exclude in the last argument. Let's say you want to exclude the `firstName` field in the `Person` class, you can use this snippet:

```java
Populator populator = new PopulatorBuilder().build();
Person person = populator.populateBean(Person.class, "firstName");
```

### 2.2 Using the `@Exclude` annotation

You can also annotate fields to exclude using the `io.github.benas.jpopulator.api.Exclude` annotation:

```java
public class Person {

   @Exclude
   private String firstName;

}
```

In this example, the `firstName` field will be excluded by jPopulator.

**Note:** Adding an annotation on a field is fine for beans you that you can modify. If you are not able to add this annotation on your bean, you can always use the `Populator` API (which is less intrusive).