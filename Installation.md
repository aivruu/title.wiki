• To import the library to your project, you have two options, can use a dependency manager such as **Maven** or **Gradle**, or can import the library jar to project BuildPath.

jars:
  - `XTitle-lib-1.0.1.jar` -> Contains all the library components. API and Library files.
  - `XTitle-api-1.0.1.jar` -> Contains the library API files.
  - `XTitle-adapt-v1_release-version.jar` -> Contains the files of every adapt. Example: `XTitle-adapt-v1_8_R3-1.0.1.jar`

If you're using a Dependency Manager, must be insert the `repository` -> `https://jitpack.io/` and the `dependencies`.

Dependencies:
  - `com.github.InitSync:XTitle:1.0.1` -> Import all the library components
  - `com.github.InitSync.XTitle:lib:1.0.1` -> Import the `library` subproject
  - `com.github.InitSync.XTitle:api:1.0.1` -> Import the `api` subproject
  - `com.github.InitSync.XTitle:adapt-v1_release:1.0.1` -> Import the adapt for that release, so: `1.8.8 -> adapt-v1_8_R3`. Can view the adapts available [here](https://github.com/InitSync/XTitle/tree/main/adapt)

Let's go to see some examples.

# Gradle Kotlin DSL
```Gradle
repositories {
  maven("https://jitpack.io/")
  mavenCentral()
}

dependencies {
  // Imports the 'lib' and 'api' subprojects, and the adapt 'v1_8_R2' for 1.8.3
  implementation("com.github.InitSync.XTitle:lib:1.0.1")
  implementation("com.github.InitSync.XTitle:api:1.0.1")
  implementation("com.github.InitSync.XTitle:adapt-v1_8_R2:1.0.1")
}

tasks {
  shadowJar {
    relocate("net.xtitle", "com.yourpackage.libs.xtitle")
    minimize()
  }
}
```

# Maven
```Xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io/</url>
  </repository>
</repositories>

<dependencies>
  <!-- Imports all the library components. -->
  <dependency>
    <groupId>com.github.InitSync</groupId>
    <artifactId>XTitle</artifactId>
    <version>1.0.1</version>
    <scope>compile</scope>
  </dependency>
</dependencies>

<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.3.0</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>shade</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <relocations>
      <relocation>
        <pattern>net.xtitle</pattern>
        <!-- Relocates the library package into your project package. -->
        <shadedPattern>com.yourpackage.libs.xtitle</shadedPattern>
      </relocation>
    </relocations>
  </configuration>
</plugin>
```

• Made this the library must be appear you as an external library.
