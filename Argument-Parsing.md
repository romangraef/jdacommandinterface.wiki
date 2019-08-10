Argument parsing is done in two steps. 

### Argument splitting

First the command line is split into individual parts depending on the number of arguments required. If the command also has a varargs argument any excess arguments are put in the vararg, if it isn't varargs it will stop after the last split and leave the rest in the last argument. 

Examples: 

```
2 args + 1 vararg:
"a b c d e f g"
"a", "b", ["c", "d", "e", "f", "g"]

3 args:
"a b c d e f g"
"a", "b", "c d e f g"

1 vararg:
"a b c d e f g"
["a", "b", "c", "d", "e", "f", "g"]
```

#### The conversion
The second step is to convert each individual argument, whether vararg or not, into the appropiate type. This is done by using the method signature to grab the required type and search for fitting [`Converter`s](Converters)