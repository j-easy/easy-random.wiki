# Bean Validation support

jPopulator can introspect fields annotated with [Bean Validation API](http://www.beanvalidation.org) annotations and generate random values according to declared validation constraints. Let's see an example, here is a `Person` class:

```java
public class Person {

    private String name;

    @javax.validation.constraints.Past
    private Date birthDate;

    // constructors, getters and setters omitted
}
```

If you populate a `Person` bean using jPopulator, the generated value for `birthDate` field will be a random date in the past. This feature allows you to generate valid random data according to constraints already defined on your beans.

You can find a complete example of bean validation support [here](https://github.com/benas/jPopulator/blob/master/src/test/java/io/github/benas/jpopulator/impl/BeanValidationTest.java).

**Note:** Currently, as of version 1.1, jPopulator can generate random valid data for all Bean Validation API annotations except `@Pattern` and `@Digits`. Support for these annotations is planned for a future release.