# Excluding fields

You can exclude fields from being populated in two ways:

#### Either declaratively with the `@Exclude` annotation

```java
class Person {

    private String name;

    @Exclude
    private int age;
}
```

#### Or programmatically like this:

```java
EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder().build();
Person person = enhancedRandom.nextObject(Person.class, "age");

// or

EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder()
   .exclude(FieldPredicates.named("age").and(FieldPredicates.ofType(Integer.class)).and(FieldPredicates.inClass(Person.class)))
   .build();
Person person = enhancedRandom.nextObject(Person.class);

// or

EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder()
   .exclude(FieldPredicates.ofType(Integer.class)) // this will exclude all fields of type Integer in the object graph
   .build();
Person person = enhancedRandom.nextObject(Person.class);

// or

EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder()
 .randomize(FieldPredicates.named("age").and(FieldPredicates.ofType(Integer.class)).and(FieldPredicates.inClass(Person.class)), new SkipRandomizer())
   .build();
Person person = enhancedRandom.nextObject(Person.class);
```

The second argument of the `enhancedRandom.nextObject` method is a var arg list of fields to exclude.

The `SkipRandomizer` is a typical implementation of the [Null Object Pattern](https://en.wikipedia.org/wiki/Null_Object_pattern) and allows you to skip fields from being populated.