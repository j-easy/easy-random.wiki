# Spring Support

You can use jPopulator in your Spring based application thanks to the built-in  `io.github.benas.jpopulator.spring.JPopulatorFactoryBean`. This factory bean allows you to create jPopulator instances as beans in you Spring's application context.

### 1. Using default randomizers

If you need to use jPopulator as a Spring bean with default randomizers, you can simply declare it as follows in your Spring configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- declare jPopulator bean -->
    <bean id="populator" class="io.github.benas.jpopulator.spring.JPopulatorFactoryBean"/>

</beans>
```

You can then get the bean from the application context:

```java
ApplicationContext applicationContext = new ClassPathXmlApplicationContext("application-context.xml");
Populator populator = (Populator) applicationContext.getBean("populator");
```

### 2. Registering a custom randomizer

If you want to register a custom randomizer , you can use the following configuration sample:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- declare jPopulator bean -->
    <bean id="populator" class="io.github.benas.jpopulator.spring.JPopulatorFactoryBean">
        <property name="randomizers">
            <list value-type="java.util.ArrayList">
                <ref bean="emailRandomizerBean"/>
            </list>
        </property>
    </bean>

    <!-- declare the custom randomizer bean -->
    <bean id="emailRandomizerBean" class="io.github.benas.jpopulator.spring.RandomizerBean">
        <constructor-arg type="java.lang.Class" index="0" value="io.github.benas.jpopulator.beans.Person"/>
        <constructor-arg type="java.lang.Class" index="1" value="java.lang.String"/>
        <constructor-arg value="email"/>
        <constructor-arg>
            <bean class="io.github.benas.jpopulator.randomizers.EmailRandomizer"/>
        </constructor-arg>
    </bean>


</beans>
```

In this example, we have registered a custom randomizer `EmailRandomizer` that will generate custom emails for the field `email` of type `String` in the `Person` class.