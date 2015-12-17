### Prerequisite

jPopulator requires a Java 1.6+ runtime.

### Build instructions

To build jPopulator from sources, you need to have git and maven installed and set up.

Please follow these instructions :

* `$>git clone https://github.com/benas/jPopulator.git`
* `$>mvn install`

### Maven usage

In order to use jPopulator in your maven based project, add the following dependency to your `pom.xml` :

```xml
<dependency>
    <groupId>io.github.benas</groupId>
    <artifactId>jpopulator</artifactId>
    <version>1.2.0</version>
</dependency>
```

If you need to use current snapshot version (1.3.0-SNAPSHOT), add the following repository in your `pom.xml`:

```xml
<repository>
    <id>ossrh</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</repository>
```