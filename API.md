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