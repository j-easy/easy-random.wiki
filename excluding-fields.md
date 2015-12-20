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
Populator populator = aNewPopulator().build();
Person person = populator.populateBean(Person.class, "age");
```

The second argument of the `populator.populateBean ` method is a var arg list of fields to exclude.