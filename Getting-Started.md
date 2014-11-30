### Prerequisite

jPopulator requires a Java 1.6+ runtime.

### Build instructions

To build jPopulator from sources, you need to have git and maven installed and set up.

Please follow these instructions :

* `$>git clone https://github.com/benas/jPopulator.git`
* `$>mvn package`
* jPopulator core jar file `jpopulator-1.0.1.jar` will be generated in the `target` folder

### Ho to use jPopulator

jPopulator has two dependencies : `commons-beanutils` and `commons-lang`. You have to add these two jars in addition to the `jpopulator-1.0.1.jar` to your application's classpath.

If you use maven, you should add the following dependency to your pom.xml :

```xml
<dependency>
    <groupId>io.github.benas</groupId>
    <artifactId>jpopulator</artifactId>
    <version>1.0.1</version>
</dependency>
```