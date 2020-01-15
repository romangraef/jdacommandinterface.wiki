Converters are a system to automatically convert text into Java objects. This mostly used for converting the arguments of commands, but also for converting awaited text, or user input you got through other means. This conversion isn't automatic, but rather you have to register a `Converter` for every type you want to use as command argument (etc). There are some pre-installed types, like: 

 - `String`
 - `Boolean` and `bool`
 - `Integer` and `int`
 - `Long` and `long`
 - `Color`
 - `User`
 - `Role`
 - `ISnowflake`
 - `TextChannel`

### Registering a new converter.

You can define a new converter via
```java
public class SomethingConverter implements Converter<Something> {
    @Override
    public Something convert(Context context, String arg) throws ConversionException {/* ... */}
}
```
You can throw a ConversionException is the supplied userinput is invalid, and supply a text message alongside.

You can register the converter by using 
```java
Converters.registerConverter(Something.class, somethingConverterInstance);
// or via a lambda
Converters.registerConverter(Something.class, (context, arg) -> /* ... */);
```

### Using converters

In most places the converters will be automatically used for you, but if you want to manually convert some text you can do that by using `Converters.convert(Class<T>, Context, String)`:
```java
try {
    Converters.convert(TextChannel.class, ctx, someUserInput);
} catch (NoConverterFoundException e) {
    // can be ignored if you are sure you have a corresponding converter registered (or for standard converters).
}
```
This method can also throw a ConversionException, which can be intercepted as well, but it is rather recommended to [use a global errorhandler](Error-Handling).

If you find yourself to specifically need a `Converter`, while not actually needing to convert something, you can directly get the converter by using `Converters.findConverter(Class<T>)`.