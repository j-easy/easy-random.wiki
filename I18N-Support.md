# I18N Support

jPopulator supports internationalized values for the built-in randomizers since it loads them from the resource bundle `io/github/benas/jpopulator/data/data.properties`. This means that if your default Locale is xx_YY, you can simply put a `data_xx_YY.properties` in the package `io/github/benas/jpopulator/data` of your classpath and jPopulator will use it automatically!

You can find an example of i18n support [here](https://github.com/benas/jPopulator/blob/master/src/test/java/io/github/benas/jpopulator/impl/I18NTest.java).