## The `EnhancedRandom` interface

The key API of Random Beans is the [EnhancedRandom](https://github.com/benas/random-beans/blob/master/random-beans/src/main/java/io/github/benas/randombeans/api/EnhancedRandom.java#L36) abstract class. You can generate a random instance of any Java type using the `nextObject(Class type)` method or the `random(Class type)` static method. Random Beans will introspect your object type hierarchy, generate an instance for each nested bean and populate it with random data.

Random Beans comes with a default implementation of the `EnhancedRandom` interface that you can create using the `EnhancedRandomBuilder` API :

```java
EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder().build();
```

The `EnhancedRandomBuilder` is the main entry point to set all parameters:

```java
EnhancedRandom random = aNewEnhancedRandomBuilder()
   .maxCollectionSize(10)
   .maxStringLength(20)
   .charset(forName("UTF-8"))
   .dateRange(today, tomorrow)
   .timeRange(nine, five)
   .scanClasspathForConcreteTypes(true)
   .seed(123L)
   .build();
```