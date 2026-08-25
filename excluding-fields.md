# Excluding fields

You can exclude fields from being populated in two ways:

#### Either declaratively with the `@Exclude` annotation:

```java
class Person {

    private String name;

    @Exclude
    private int age;
}
```

#### Or programmatically like this:

```java
EasyRandomParameters parameters = new EasyRandomParameters().excludeField(FieldPredicates.named("age"));
EasyRandom easyRandom = new EasyRandom(parameters);
Person person = easyRandom.nextObject(Person.class);

// or

EasyRandomParameters parameters = new EasyRandomParameters()
   .excludeField(FieldPredicates.ofType(Integer.class)); // this will exclude all fields of type Integer in the object graph
EasyRandom easyRandom = new EasyRandom(parameters);
Person person = easyRandom.nextObject(Person.class);

// or

EasyRandomParameters parameters = new EasyRandomParameters()
   .randomize(FieldPredicates.named("age").and(FieldPredicates.ofType(Integer.class)).and(FieldPredicates.inClass(Person.class)), new SkipRandomizer());
EasyRandom easyRandom = new EasyRandom(parameters);
Person person = easyRandom.nextObject(Person.class);
```

The `SkipRandomizer` is a typical implementation of the [Null Object Pattern](https://en.wikipedia.org/wiki/Null_Object_pattern) and allows you to skip fields from being populated.

### Excluding a nested field path

Use `FieldPredicates.path` to exclude a field at a specific location in the object graph. Paths are dot-separated and start at the root object:

```java
EasyRandomParameters parameters = new EasyRandomParameters()
   .excludeField(FieldPredicates.path("address.street.name"));
```

`path` can be combined with the other field predicates, such as `ofType` and `inClass`.

For predicates that need the current randomization context directly, implement `ContextAwareFieldPredicate` and pass it to `excludeField`:

```java
ContextAwareFieldPredicate predicate = (field, context) ->
   context != null && field.getName().equals("name")
      && context.getCurrentField().equals("address.street");

EasyRandomParameters parameters = new EasyRandomParameters().excludeField(predicate);
```
