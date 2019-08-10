A command is a class which extends `Command` and has a `@CommandDescription` annotation. It can also have a `@Checks` annotation, which contains possible checks which have to be true for command execution to take place.

```java
@CommandDescription(
        name = "commandname",
        triggers = {"commandline1", "commandline2"}, // user input
        description = "Short help message for the help command",
        longDescription = "Long description for the help command",
        usage = {
                "commandline1 <argName1> <argname2>",
                "commandline2 123 orAnExample",
                "for the help message"
        }
)
@Checks({Check.DEVELOPER_ONLY, Check.ADMIN_ONLY}) // for server-admins or for developers only
public class ClassName extends Command {
    /* [...] */
}
```

Once the command is executed by an end-user with the right permissions the `execute` method of the class is called. The arguments of the command will also be automatically converted to those needed by the method. The first argument always has to be of type `Context`, which contains meta-information about the command invocation like the channel, author, etc. It can be also used for some reply shortcuts like `.send()`.
```java
public void execute(Context ctx, ArgType1 argName1, ArgType2 argName2, ArgType3... optionallyVarargs) {
    if (argName1.someMethod()) {
        ctx.send("Hello, World").queue();
    }
    for (ArgType3 element : optionallyVarargs) {
        ctx.send(argName2.someMethod(element)).queue();
    }
}
```

For further information on how arguments can be handled see [Converters](Converters) or [Argument Parsing](Argument Parsing)

### Registering commands

Commands can be registered by either providing an manual instance to `CommandListenerBuilder#addCommand(Command)` (in order to pass information to the constructor or for singletons), or can be automatically constructed by finding all `Command`s in a package via `CommandListenerBuilder#findCommands(String)`. This is not recursive, so searching `tdl.example.a` won't find commands inside the package `tdl.example.a.b`.