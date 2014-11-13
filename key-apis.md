# jPopulator Key API

The central peace of jPopulator is the `Populator` interface:

```java
public interface Populator {

    /**
    * Populate a java bean instance for the given type.
    *
    * @param type the type for which a java bean instance will be populated
    * @return a populated instance of the given type
    */
    <T> T populateBean(final Class<T> type);

    /**
    * Populate a random number of java bean instances for the given type.
    *
    * @param type the type for which java bean instances will be populated
    * @return a list of populated instances of the given type
    */
    <T> List<T> populateBeans(final Class<T> type);

    /**
    * Populate a fixed number of java bean instances for the given type.
    *
    * @param type the type for which java bean instances will be populated
    * @param size the number of instances to populate
    * @return a list of populated instances of the given type
    */
    <T> List<T> populateBeans(final Class<T> type, int size);

}
```

You can populate a single instance or a random or fixed number of instances of any Java type. jPopulator will introspect your object type hierarchy, generate an instance for each nested bean and populate it with random data.

jPopulator comes with a default implementation of the `Populator` interface that you can create using the `PopulatorBuilder` API :

```java
Populator populator = new PopulatorBuilder().build();
```

**Note** : The type of the object to populate must provide a default constructor and a public setter for each field (so that jPopulator can instantiate it and set random values to its fields). If your object is a [standard java bean](http://en.wikipedia.org/wiki/JavaBeans), default constructor and setters would be already defined in your object.

