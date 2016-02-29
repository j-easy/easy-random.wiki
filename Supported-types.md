# Supported types

### 1. Java types

By default, Random Beans can generate random values for all Java built-in types (primitive and boxed) : int, long, String, Boolean, etc

### 2. Enumeration types

Enumeration types are also supported. In the [previous example](https://github.com/benas/random-beans/wiki), Random Beans generated random values for enum type `Gender`. Random Beans will pick up a random value from the enumeration values set and set it to the field of the enumeration type.

### 3. Arrays and Collection types

Random Beans can handle arrays and collection types defined in the [Java Collections Framework](http://docs.oracle.com/javase/tutorial/collections/).

You can also use a custom randomizer to populate a collection with random elements. Let's see an example:

```java
public class Transaction {
   private Set<Account> accounts;
}
```

You can create a custom `AccountRandomizer` and use it as a delegate with the built-in `SetRandomizer`:

```java
Randomizer<Account> accountRandomizer = new Randomizer<Account>() {

   private EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder().build();

   @Override
   public Account getRandomValue() {
      return enhancedRandom.nextObject(Account.class);
   }

};

EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder()
       .randomize(FieldDefinitionBuilder.field().named("accounts").ofType(Set.class).inClass(Transaction.class), new SetRandomizer<Account>(accountRandomizer))
.build();

Transaction transaction = enhancedRandom.nextObject(Transaction.class);
```

In this example, we use the `SetRandomizer` that generates a random number of accounts using the `AccountRandomizer`.

Random Beans comes with several randomizers for collections types defined in the Java Collection Framework:

* `io.github.benas.randombeans.randomizers.collection.ListRandomizer`
* `io.github.benas.randombeans.randomizers.collection.SetRandomizer`
* `io.github.benas.randombeans.randomizers.collection.QueueRandomizer`
* `io.github.benas.randombeans.randomizers.collection.MapRandomizer`

You can use these collection randomizers with a delegate randomizer in which you define how to generate random elements in the collection.

### 4. Date and Time types

#### 4.1 Java 8 Date Time API types

As of version 3.0, Random Beans supports populating random values for JSR 310 types.

In order to add support for Java 8 Date types, you need to add the following module:

```xml
<dependency>
   <groupId>io.github.benas</groupId>
   <artifactId>random-beans-java8</artifactId>
</dependency>
```

#### 4.2 Joda Time types

As of version 1.2, Random Beans can generate random values for the following [Joda Time](http://www.joda.org/joda-time/) types:

* `org.joda.time.DateTime`
* `org.joda.time.LocalDate`
* `org.joda.time.LocalTime`
* `org.joda.time.LocalDateTime`
* `org.joda.time.Duration`
* `org.joda.time.Period`
* `org.joda.time.Interval`

In order to add support for Joda Time types, you need to add the following module:

```xml
<dependency>
   <groupId>io.github.benas</groupId>
   <artifactId>random-beans-jodatime</artifactId>
</dependency>
```