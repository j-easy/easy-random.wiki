## The `EnhancedRandom` class

The key API of Random Beans is the [EnhancedRandom](https://github.com/benas/random-beans/blob/master/random-beans/src/main/java/io/github/benas/randombeans/api/EnhancedRandom.java#L36) abstract class. You can generate a random instance of any Java type using the `nextObject(Class type)` method or the `random(Class type)` static method. Random Beans will introspect your object type hierarchy, generate an instance for each nested bean and populate it with random data.

Random Beans comes with a default implementation of the `EnhancedRandom` interface that you can create using the `EnhancedRandomBuilder` API :

```java
EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder().build();
```

## The `Randomizer` interface

By default, Random Beans generates random values according to field type. For example, if you have the following `Person` class:

```java
class Person {
    private String name;
}
```

the field `name` will be set to a random String, say `dfrt0Xgyhu`, which is completely meaningless since it is generated randomly.

You may want to generate random data that would be meaningful according to the field it is assigned to. For instance, how to tell Random Beans that the `name` field is actually a name and its value should be randomly generated from the list `{"John","Brad","Tommy"}` ?

This is where randomizers come to play. A randomizer is an implementation of the `Randomizer<T>` interface that controls how to generate random values for the type T :

```java
@FunctionalInterface
public interface Randomizer<T> {

    /**
    * Generate a random value for the given type.
    *
    * @return a random value for the given type
    */
    public T getRandomValue();

}
```

Let's create a custom randomizer that generates random names:

```java
public class NameRandomizer implements Randomizer<String> {

    private List<String> names = Arrays.asList("John", "Brad", "Tommy");

    @Override
    public String getRandomValue() {
        return names.get(new Random().nextInt(2));
    }

}
```

Now the question is how to tell Random Beans to use this randomizer to generate
random names in the `name` field of the `Person` type?

You can do that in two ways:

#### Either declaratively using the `@Randomizer` annotation:

```java
class Person {

    @Randomizer(NameRandomizer.class)
    private String name;
}
```

Note: `@Randomizer` annotation requires a randomizer with a default constructor. If the randomizer provides a constructor with arguments, you need to use the `@RandomizerArgument` annotation. You can find an example [here](https://github.com/benas/random-beans/blob/master/random-beans/src/test/java/io/github/benas/randombeans/beans/TestData.java#L33).

#### Or programmatically by registering the randomizer like this:

```java
EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder()
   .randomize(FieldDefinitionBuilder.field().named("name").ofType(String.class).inClass(Person.class).get(), new NameRandomizer())
   .build();
```

This snippet tells Random Beans to use the `NameRandomizer` to generate random values for the field named `name` of type `String` in the `Person` type.

**Note: The field type is mandatory and must be specified otherwise an `IllegalArgumentException` will be thrown for the ambiguous field definition**

#### Built-in randomizers

Random Beans comes with several built-in randomizers for commom attributes such as first name, last name, email, city, country, etc. These randomizers can be found in the [io.github.benas.randombeans.randomizers](https://github.com/benas/random-beans/tree/master/random-beans-randomizers/src/main/java/io/github/benas/randombeans/randomizers) package of the `random-beans-randomizers` module. Of course, as we have just seen, you can provide your custom randomizers and use them with Random Beans.

## The `ContextAwareRandomizer` interface

The `ContextAwareRandomizer` extends `Randomizer` by giving access to the `RandomizerContext`. The `RandomizerContext` provides information like:

* The target type being randomized
* The current object being randomized
* The current field being randomized
* etc

A `ContextAwareRandomizer` will get the randomization context injected during the process and will be able to generate random values depending on the context.