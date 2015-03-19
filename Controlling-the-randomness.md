# Controlling the randomness

In this section, you will see how it is possible to control how jPopulator generates random values. Let's consider the following classes :

![](https://github.com/benas/jPopulator/raw/master/site/person.png)

By default, jPopulator generates random values according to field type. For example, the String field named `firstName` of the `Person` class will be set to a random String, say `dfrtgyhu`, which is completely meaningless since it is generated randomly.

You may want to generate random data that would be meaningful according to the field it is assigned to. For instance, how to tell jPopulator that the `firstName` field is actually a first name and its value should be randomly generated from the list `{"John","Brad","Tommy"}` ?

This is where randomizers come to play. A randomizer is an implementation of the `Randomizer<T>` interface that controls how to generate random values for the type T :

```java
public interface Randomizer<T> {

    /**
    * Generate a random value for the given type.
    *
    * @return a random value for the given type
    */
    public T getRandomValue();

}
```

The following is a custom randomizer implementation that generates first names from a resource bundle :

```java
public class FirstNameRandomizer implements Randomizer<String> {

    private Random random;

    /**
    * First names array from which the random value should be generated.
    */
    private String[] firstNames;

    public FirstNameRandomizer() {
        this.random = new Random();
        this.firstNames = ResourceBundle.getBundle("io/github/benas/jpopulator/data/data")
                                        .getString("firstNames").split(",");
    }

    @Override
    public String getRandomValue() {
        return firstNames[random.nextInt(firstNames.length)];
    }

}
```

Now, to register this custom randomizer within jPopulator, you can use the `PopulatorBuilder` API as follows:

```java
Populator populator = new PopulatorBuilder()
        .registerRandomizer(Person.class, String.class, "firstName", new FirstNameRandomizer())
        .build();
```

This tells jPopulator to generate random values for the `String` field named `firstName` declared in the `Person` class using the `FirstNameRandomizer`.

jPopulator comes with several built-in randomizers for commom attributes such as first name, last name, email, city, country, etc. These randomizers can be found in the [io.github.benas.jpopulator.randomizers](https://github.com/benas/jPopulator/tree/master/src/main/java/io/github/benas/jpopulator/randomizers) package. Of course, as we have just seen, you can provide your custom randomizers and use them with jPopulator.