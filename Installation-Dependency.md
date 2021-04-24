## Mesh is available to use with both Maven and Gradle (via Maven Central).

It's recommended to shade and relocate it to avoid conflicts with other plugins.

***

<p>&nbsp;</p>

### Maven
```xml
	<dependency>
	    <groupId>us.figt</groupId>
	    <artifactId>Mesh</artifactId>
	    <version>VERSION</version>
	</dependency>
```

[Read the Maven relocating example here](https://maven.apache.org/plugins/maven-shade-plugin/examples/class-relocation.html).


### Gradle
```gradle
implementation group: 'us.figt', name: 'Mesh', version: 'VERSION'
```

[Read the Gradle Shadow relocating example here](https://imperceptiblethoughts.com/shadow/configuration/relocation/).


### Others
[Here you can find how to use it with other dependency management tools](https://mvnrepository.com/artifact/us.figt/Mesh).