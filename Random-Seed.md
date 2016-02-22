### Setting the seed parameter

The `EnhancedRandom` API can be configured with a `seed` option in order to generate the same random instances:

```java
EnhancedRandom enhancedRandom = EnhancedRandomBuilder.aNewEnhancedRandomBuilder()
   .seed(123L)
   .build();

String string = enhancedRandom.nextObject(String.class);
```

Using the same seed, each run of this snippet will produce the same `String`. This feature is useful when you want stable random values across JVM restarts (in tests for instances).