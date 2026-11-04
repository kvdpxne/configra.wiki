# Installation

This page covers adding Configra to a build, the module dependency graph, artifact coordinates, and the requirements for building from source.

## Requirements

|    Requirement   |                  Version                 |                                                      Notes                                                      |
|:----------------:|:----------------------------------------:|:---------------------------------------------------------------------------------------------------------------:|
| JDK              | 25                                       | Required. Temurin or Oracle recommended.                                                                        |
| Build tool       | Gradle (wrapper)                         | A Gradle wrapper is bundled with the repository — no separate installation is needed when building from source. |
| Maven (optional) | Any version supporting the generated POM | Only needed if you consume Configra through Maven.                                                              |

Configra targets **JDK 25**; there is no multi-release JAR or lower-target fallback. If your build runs on an earlier JDK, Configra will not load.

## Module dependency graph

Configra is published as a set of modules. Only `configra-core` is required for typical use; the rest are opt-in.

```
configra-core
 ├── configra-api
 ├── configra-options
 ├── configra-spi
 ├── configra-escape
 └── configra-exceptions

configra-formats-ini         → depends on core
configra-formats-properties  → depends on core

configra-schema              → depends on core
configra-extras-diff         → depends on core
configra-extras-io           → depends on core
configra-extras-watch        → depends on core
configra-extras-util         → depends on core
```

Adding `configra-core` transitively provides `api`, `options`, `spi`, `escape`, and `exceptions`. Format and extras modules are pulled in only when you declare them.

## Artifact coordinates

|       Module      | Group ID |         Artifact ID         |
|:-----------------:|:--------:|:---------------------------:|
| Core              | me.kvd   | configra-core               |
| API               | me.kvd   | configra-api                |
| Options           | me.kvd   | configra-options            |
| SPI               | me.kvd   | configra-spi                |
| Escape            | me.kvd   | configra-escape             |
| Exceptions        | me.kvd   | configra-exceptions         |
| INI format        | me.kvd   | configra-formats-ini        |
| Properties format | me.kvd   | configra-formats-properties |
| Schema            | me.kvd   | configra-schema             |
| Extras — diff     | me.kvd   | configra-extras-diff        |
| Extras — I/O      | me.kvd   | configra-extras-io          |
| Extras — watch    | me.kvd   | configra-extras-watch       |
| Extras — util     | me.kvd   | configra-extras-util        |

Replace `VERSION` in the snippets below with the release you intend to use.

## Gradle (Kotlin DSL)

Minimal setup — INI only:

```kotlin
plugins {
  java
}

repositories {
  mavenCentral()
}

dependencies {
  implementation("me.kvd:configra-core:VERSION")
  implementation("me.kvd:configra-formats-ini:VERSION")
}
```

Full setup — INI, properties, schema, and extras:

```kotlin
dependencies {
  implementation("me.kvd:configra-core:VERSION")
  implementation("me.kvd:configra-formats-ini:VERSION")
  implementation("me.kvd:configra-formats-properties:VERSION")
  implementation("me.kvd:configra-schema:VERSION")
  implementation("me.kvd:configra-extras-diff:VERSION")
  implementation("me.kvd:configra-extras-io:VERSION")
  implementation("me.kvd:configra-extras-watch:VERSION")
}
```

## Gradle (Groovy DSL)

Minimal setup — INI only:

```groovy
dependencies {
  implementation 'me.kvd:configra-core:VERSION'
  implementation 'me.kvd:configra-formats-ini:VERSION'
}
```

## Maven

Minimal setup — INI only:

```xml
<dependencies>
  <dependency>
    <groupId>me.kvd</groupId>
    <artifactId>configra-core</artifactId>
    <version>VERSION</version>
  </dependency>
  <dependency>
    <groupId>me.kvd</groupId>
    <artifactId>configra-formats-ini</artifactId>
    <version>VERSION</version>
  </dependency>
</dependencies>
```

## Building from source (local installation)

If you need an unreleased snapshot or want to build Configra locally:

```bash
git clone https://github.com/kvdpxne/configra.git
cd configra
./gradlew build
./gradlew publishToMavenLocal
```

`publishToMavenLocal` installs every subproject into your local Maven repository (`~/.m2/repository`), after which you can depend on the coordinates above from any local build without a remote repository.

Other useful tasks:

|              Task             |                            Purpose                            |
|:-----------------------------:|:-------------------------------------------------------------:|
| ./gradlew build               | Compile, test, and produce JARs for all modules.              |
| ./gradlew test                | Run JUnit 5 tests only.                                       |
| ./gradlew publishToMavenLocal | Install all modules into ~/.m2/repository.                    |
| ./gradlew publishAll          | Publish every subproject to the configured remote repository. |

### Signing (optional)

Remote publication supports optional in-memory PGP signing. Provide the key and passphrase through Gradle properties:

```properties
signing.secretKey=...
signing.password=...
```

If these properties are absent, the build skips signing rather than failing.

## Snapshots and development versions

Development builds are not published as `-SNAPSHOT` artifacts by default. To use an unreleased version:

1. Clone the repository.
2. Check out the commit or branch you need.
3. Run `./gradlew publishToMavenLocal`.
4. Depend on the coordinates above with the version produced by the build.

## Verifying the installation

A minimal smoke test:

```java
import java.nio.file.Path;
import me.kvd.configra.PropertyKey;
import me.kvd.configra.core.ConfigFile;

System.out.println(
  ConfigFile.load(Path.of("server.ini"), IniFormat.INSTANCE)
    .get(PropertyKey.integer("server.port", 8080))
);
```

If this compiles and runs without a `NoClassDefFoundError`, all required modules are on the classpath.

## Next steps

- [Quick Start](https://quick-start/) — load, read, and save a configuration.
- [Modules Overview](https://modules-overview/) — what each module provides and when to include it.
- [ConfigFile](https://configfile/) — the core type and its API.
