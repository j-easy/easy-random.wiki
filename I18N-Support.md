# I18N Support

Random Beans supports internationalized values for the built-in randomizers since it loads them from the resource bundle `io/github/benas/randombeans/data/data.properties`. This means that if your default Locale is xx_YY, you can simply put a `data_xx_YY.properties` in the package `io/github/benas/randombeans/data` of your classpath and Random Beans will use it automatically!