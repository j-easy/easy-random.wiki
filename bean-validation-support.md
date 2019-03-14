# Bean Validation support

Easy Random can introspect fields annotated with [Bean Validation API](http://www.beanvalidation.org) annotations and generate random values according to declared validation constraints. Let's see an example, here is a `Person` class:

```java
public class Person {

    private String name;

    @javax.validation.constraints.Past
    private Date birthDate;

    // constructors, getters and setters omitted
}
```

If you populate a `Person` bean using Easy Random, the generated value for `birthDate` field will be a random date **in the past**. This feature allows you to generate **valid** random data according to constraints already defined on your beans.

Heads up! In order to activate Bean Validation support, you need to add the `easy-random-bean-validation` dependency to your project:

```xml
<dependency>
   <groupId>org.jeasy</groupId>
   <artifactId>easy-random-bean-validation</artifactId>
   <version>${latest.version}</version>
</dependency>
```

**Note:** Currently, Easy Random can generate random valid data for all Bean Validation API annotations except `@Digits`. Support for this annotation is planned for a future release.