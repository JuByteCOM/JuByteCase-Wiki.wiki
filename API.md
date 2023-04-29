# JuByteCaseAPI Installation

To use the JuByteCaseAPI in your project, you can add it as a dependency in your `pom.xml` or `build.gradle` file.

## Maven

Add the following repository and dependency to your `pom.xml` file:

```xml
<repositories>
    <repository>
        <id>jubyte-repo</id>
        <url>https://maven.jubyte.de/releases</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>de.jubyte</groupId>
        <artifactId>jubyte-case-api</artifactId>
        <version>2.0.0</version>
    </dependency>
</dependencies>
```

## Gradle

Add the following repository and dependency to your `build.gradle` file:

```gradle
repositories {
    maven {
        url 'https://maven.jubyte.de/releases'
    }
}

dependencies {
    implementation 'de.jubyte:jubyte-case-api:2.0.0'
}
```

After adding the dependency, you can use the classes and methods provided by the JuByteCaseAPI in your project.

# Registering JuByteCaseAPI in your Plugin

To use the JuByteCaseAPI in your plugin, you need to first add the API as a dependency to your project, as explained in the previous answer. Then, you can register the API in your plugin by calling the `getInstance()` method and storing the returned instance in a variable:

```java
CaseAPI api = CaseAPI.getInstance();
```

Once you have an instance of the API, you can use it to get instances of the `CasePlayerAPI` and `CaseLogAPI` interfaces, which allow you to manage player cases and their logs, respectively:

```java
CasePlayerAPI playerApi = api.getCasePlayerApi();
CaseLogAPI logApi = api.getCaseLogApi();
```

With these interfaces, you can interact with the case opening system and access player data and case opening logs. 
```

Note that to use the API, you need to have JuByteCase plugin installed on your server, since the API interacts with the plugin's database.