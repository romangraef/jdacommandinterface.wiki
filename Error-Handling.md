Errors can occur in various parts throughout your bot, such as the command parsing, the actual execution of your command, or in some other framework, like a database. Even though you can sometimes directly catch an exception and act upon it, you can also inform the user or execute other actions based on the Exception in a centralised fashion. For that you can register an `ErrorHandler` for a specific Exception type. This handler will then be called for all thrown exceptions that aren't catched by your execution flow, or are manually submitted via `Context#captureError(Exception)`. 

### Registering an ErrorHandler

You can create an ErrorHandler like so: 
```java
@RegisterErrorHandler
public class SomethingHandler extends ErrorHandler<Something> {
    public void handle(Throwable throwable, Context ctx) { /* ... */ }
}
```

You can easily register an Errorhandler with your `CommandListenerBuilder`:
```java
commandListenerBuilder.discoverErrorHandlers("tdl.example.errorhandlers");
```
This is not recursive, so searching `tdl.example.a` won't find handlers inside the package `tdl.example.a.b`.
