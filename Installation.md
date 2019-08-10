## JDACommandInterface is split into three main parts.

 - The `core` package which contains the command features as well as error handling.
 - The `awaiter` package which contains an Awaiter which allows for the developer to wait for a response to a message.
 - The `listener` package which basically allows the user to auto register listeners in JDA.

### Gradle Setup

```groovy
repositories {
    mavenCentral()
    maven {
        url 'https://jitpack.io'
    }
    jcenter()
}

dependencies {
    compile group: 'net.dv8tion', name: 'JDA', version: '4.BETA.0_37'
    compile group: 'com.github.romangraef.jdacommandinterface', name: 'jdacommandinterface-core', version: '1.0.0'
    compile group: 'com.github.romangraef.jdacommandinterface', name: 'jdacommandinterface-awaiter', version: '1.0.0'
    compile group: 'com.github.romangraef.jdacommandinterface', name: 'jdacommandinterface-listener', version: '1.0.0'
}
```

Replace version with `-SNAPSHOT` to get a snapshot from the master branch instead of a stable release.
