# Spring Support

You can use Random Beans in your Spring based application thanks to the built-in  `io.github.benas.randombeans.spring.EnhancedRandomFactoryBean`. This factory bean allows you to create `EnhancedRandom` instances as beans in you Spring's application context.

### 1. Using default randomizers

If you need to use `EnhancedRandom` as a Spring bean with default randomizers, you can simply declare it as follows in your Spring configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- declare EnhancedRandom bean -->
    <bean id="enhancedRandom" class="io.github.benas.randombeans.spring.EnhancedRandomFactoryBean"/>

</beans>
```

You can then get the bean from the application context:

```java
ApplicationContext applicationContext = new ClassPathXmlApplicationContext("application-context.xml");
EnhancedRandom enhancedRandom = applicationContext.getBean(EnhancedRandom.class);
```

### 2. Registering a custom randomizer

#### 2.1 For a given type

If you want to register a custom randomizer for a given type, you can use the following configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="enhancedRandom" class="io.github.benas.randombeans.spring.EnhancedRandomFactoryBean">
        <property name="mappings">
            <map key-type="java.lang.Class">
                <entry>
                    <key><value>java.lang.Integer</value></key>
                    <bean class="com.acme.MyCustomRandomizer"/>
                </entry>
            </map>
        </property>
    </bean>

</beans>
```

In this example, we have registered a custom randomizer `MyCustomRandomizer` that will generate random values for _**all**_ fields of type `Integer`.

#### 2.1 For a given field

If you want to register a custom randomizer for a specific field, you can use the following configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- declare EnhancedRandom bean -->
    <bean id="enhancedRandom" class="io.github.benas.randombeans.spring.EnhancedRandomFactoryBean">
        <property name="randomizers">
            <list value-type="java.util.ArrayList">
                <ref bean="nameRandomizer"/>
            </list>
        </property>
    </bean>

    <!-- declare the custom randomizer bean -->
    <bean id="nameRandomizer" class="io.github.benas.randombeans.spring.RandomizerBean">
        <constructor-arg type="java.lang.Class" index="0" value="io.github.benas.randombeans.beans.Person"/>
        <constructor-arg type="java.lang.Class" index="1" value="java.lang.String"/>
        <constructor-arg value="name"/>
        <constructor-arg>
            <bean class="io.github.benas.randombeans.spring.NameRandomizer"/>
        </constructor-arg>
    </bean>


</beans>
```

In this example, we have registered a custom randomizer `NameRandomizer` that will generate random names for the field `name` of type `String` in the `Person` class.