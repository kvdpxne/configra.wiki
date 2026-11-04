# Quick Start

This page walks through a complete working example: load a file, read typed values, modify the configuration, save it,
and reload it. The INI and properties variants are shown side by side to demonstrate that the API is identical across
formats.

## From zero to working code in five steps

1. **Add dependencies** — `configra-core` plus one format module.
2. **Create a file** — write a minimal `server.ini` (or `server.properties`).
3. **Load it** — `ConfigFile.load(path, Format.INSTANCE)`.
4. **Read values** — declare `PropertyKey<T>` and call `getOrElse` / `require` / `find`.
5. **Modify and save** — build a new `ConfigFile` from the current one, call `save`, reload.

The rest of this page expands each step.

## Step 1 — Add dependencies

INI:

```kotlin
dependencies {
  implementation("me.kvd:configra-core:VERSION")
  implementation("me.kvd:configra-formats-ini:VERSION")
}
```

Properties:

```kotlin
dependencies {
  implementation("me.kvd:configra-core:VERSION")
  implementation("me.kvd:configra-formats-properties:VERSION")
}
```

Full instructions, including Maven and the module dependency graph, are on
the [Installation](https://github.com/kvdpxne/configra/wiki/Installation) page.

## Step 2 — Create a configuration file

**`server.ini`**

```ini
; Application settings
[server]
host = 0.0.0.0
port = 25565
[logging]
level = INFO
```

**`server.properties`**

```properties
# Application settings
server.host=0.0.0.0
server.port=25565
logging.level=INFO
```

The two files express the same configuration. INI partitions keys into sections; properties files are flat, so the
section prefix is folded into the key (`server.host`).

## Step 3 — Load the file

**INI**

```java
import java.nio.file.Path;
import me.kvd.configra.core.ConfigFile;
import me.kvd.configra.format.ini.IniFormat;

Path path = Path.of("server.ini");
ConfigFile config = ConfigFile.load(path, IniFormat.INSTANCE);
```

**Properties**

```java
import java.nio.file.Path;
import me.kvd.configra.core.ConfigFile;
import me.kvd.configra.format.properties.PropertiesFormat;

Path path = Path.of("server.properties");
ConfigFile config = ConfigFile.load(path, PropertiesFormat.INSTANCE);
```

The only difference is the `ConfigFormat` instance passed to `load`. Everything after this point is identical.

## Step 4 — Read typed values

Both formats use the same `PropertyKey<T>` API.

```java
import me.kvd.configra.PropertyKey;

PropertyKey<String>  host = PropertyKey.string("server.host", "localhost");
PropertyKey<Integer> port = PropertyKey.integer("server.port", 8080);
PropertyKey<String>  level = PropertyKey.string("logging.level", "INFO");

String hostValue  = config.get(host);      // "0.0.0.0"
int    portValue  = config.get(port);      // 25565
String levelValue = config.require(level); // "INFO"; throws if absent and no default
```

Access methods at a glance:

|      Method      |            Absent key             |         Malformed value         |                    Notes                    |
|:----------------:|:---------------------------------:|:-------------------------------:|:-------------------------------------------:|
|    `get(key)`    |     Returns the key's default     | Throws `PropertyParseException` | Most common; requires a default on the key. |
|  `require(key)`  | Throws `PropertyMissingException` | Throws `PropertyParseException` |      Use when the key must be present.      |
|   `find(key)`    |    Returns `Optional.empty()`     | Throws `PropertyParseException` |   For optional values without a default.    |

## Step 5 — Modify, save, reload

`ConfigFile` is immutable; changes produce a new instance. The rebuilt file is then written to disk and can be reloaded.

```java
import me.kvd.configra.core.ConfigBuilder;

// Build a new configuration from the current one, changing one value.
ConfigFile updated = ConfigBuilder.from(config)
  .setInt("server.port", 25566)
  .build(IniFormat.INSTANCE);

// Persist and reload.
updated.save(path);
ConfigFile reloaded = ConfigFile.load(path, IniFormat.INSTANCE);

int newPort = reloaded.get(port); // 25566
```

The properties variant is identical except for the format instance:

```java
ConfigFile updated = ConfigBuilder.from(config)
  .setInt("server.port", 25566)
  .build(PropertiesFormat.INSTANCE);
 
updated.save(path);
ConfigFile reloaded = ConfigFile.load(path, PropertiesFormat.INSTANCE);
```

## Side-by-side summary

|     Aspect      |                     INI                     |                     Properties                     |
|:---------------:|:-------------------------------------------:|:--------------------------------------------------:|
|  Format class   |            `IniFormat.INSTANCE`             |            `PropertiesFormat.INSTANCE`             |
|    Sections     |             Native (`[server]`)             |       Folded into key names (`server.host`)        |
|     Loading     | `ConfigFile.load(path, IniFormat.INSTANCE)` | `ConfigFile.load(path, PropertiesFormat.INSTANCE)` |
|     Reading     |              `config.get(key)`              |                        Same                        |
|    Building     |        `.build(IniFormat.INSTANCE)`         |        `.build(PropertiesFormat.INSTANCE)`         |
| Saving / reload |         `updated.save(path)` + load         |                        Same                        |

Everything between loading and saving is format-independent. Switching formats is a one-line change.

## Next steps

- **Detect changes** — [Diffing](https://diffing/) shows how to compare two `ConfigFile` states after a reload.
- **React to edits** — [Watching](https://watching/) monitors the file and invokes a callback on change.
- **Declare a schema** — [Schemas](https://schemas/) replaces per-call defaults with a single declaration.
- **Custom types** — [PropertyKey & PropertyCodec](https://propertykey-and-propertycodec/) shows how to add a `Duration`
  or `Path` codec.
- **INI dialect options** — [INI Reference](https://ini-reference/) covers case sensitivity, duplicate policies,
  quoting, and key styles.