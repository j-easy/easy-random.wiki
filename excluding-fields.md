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
Populator populator = aNewPopulatorBuilder().build();
Person person = populator.populateBean(Person.class, "age");

// or

Populator populator = aNewPopulatorBuilder()
   .exclude(field().named("age").ofType(Integer.class).inClass(Person.class).get())
   .build();
Person person = populator.populateBean(Person.class);
```

The second argument of the `populator.populateBean ` method is a var arg list of fields to exclude.