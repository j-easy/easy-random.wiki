# Supported types

## Java types
By default, jPopulator can generate random values for all Java built-in types (primitive and boxed) : int, long, String, Boolean, etc

Support for third party types (Joda time, Apache commons, etc) is planned for a future release. Any contribution is welcome!

## Enumeration types
Enumeration types are also supported. In the previous example, jPopulator generated random values for enum type `Gender`. jPopulator will pick up a random value from the enumeration values set and set it to the field of the enumeration type.

## Arrays and Collection types
jPopulator can also handle arrays and collection types defined in the [Java Collections Framework](http://docs.oracle.com/javase/tutorial/collections/) (Set, List, Map, etc).

For the moment, jPopulator generates empty arrays and collections. Populating collections is also planned for a future release. Any contribution is welcome!