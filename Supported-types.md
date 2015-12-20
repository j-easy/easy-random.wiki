# Supported types

### 1. Java types

By default, Random Beans can generate random values for all Java built-in types (primitive and boxed) : int, long, String, Boolean, etc

### 2. Enumeration types

Enumeration types are also supported. In the previous example, Random Beans generated random values for enum type `Gender`. Random Beans will pick up a random value from the enumeration values set and set it to the field of the enumeration type.

### 3. Arrays and Collection types

Random Beans can handle arrays and collection types defined in the [Java Collections Framework](http://docs.oracle.com/javase/tutorial/collections/) (All interfaces defined in the `java.util` package: Set, List, Map, etc).

**Note**: The field type must be a collection **interface** (and not a class):

```java
class Person {

  private List<String> nickNames; // compliant

  private ArrayList<Person> friends; // Not compliant

}
```

For the moment, Random Beans generates empty arrays and collections. Populating collections is planned for a future release. In the meanwhile, you can use a custom randomizer to populate a collection with random elements. Let's see an example:

```java
public class Transaction {

      private Set<Account> accounts;

}
```

By default, if you populate a `Transaction` object with Random Beans, you will get an empty set of accounts.
In order to generate a non-empty set, you can create a custom `AccountRandomizer` and use it as a delegate with the built-in `SetRandomizer`:

```java
Randomizer<Account> accountRandomizer = new Randomizer<Account>() {

   private Populator p = new PopulatorBuilder().build();

   @Override
   public Account getRandomValue() {
      return p.populateBean(Account.class);
   }

};

Populator populator = new PopulatorBuilder()
       .registerRandomizer(
            Transaction.class, 
            Set.class,
            "accounts",
            new SetRandomizer<Account>(accountRandomizer) 
       ).build();

Transaction transaction = populator.populateBean(Transaction.class);
```

In this example, we use the `SetRandomizer` that generates a random number of accounts using the `AccountRandomizer`.

Random Beans comes with several randomizers for collections types defined in the Java Collection Framework:

* io.github.benas.randombeans.randomizers.ListRandomizer
* io.github.benas.randombeans.randomizers.SetRandomizer
* io.github.benas.randombeans.randomizers.QueueRandomizer
* io.github.benas.randombeans.randomizers.MapRandomizer

You can use these collection populators with a delegate randomizer in which you define how to generate random elements in the collection.

### 4. Joda Time types

As of version 1.2, Random Beans can generate random values for the following [Joda Time](http://www.joda.org/joda-time/) types:

* org.joda.time.DateTime
* org.joda.time.LocalDate
* org.joda.time.LocalTime
* org.joda.time.LocalDateTime
* org.joda.time.Duration
* org.joda.time.Period
* org.joda.time.Interval