# Home

**Configra** is a modular, type-safe configuration library for JVM applications. It provides a format-agnostic node graph (`ConfigFile`), immutable configuration instances, strongly typed `PropertyKey<T>` / `PropertyCodec<T>` abstractions, and declarative schema support (`PropertySchema`, `EnumSchema`). Supported syntaxes are **INI** and **properties**, implemented as pluggable `ConfigFormat` service providers via the `spi` module; additional formats can be added by implementing the same interface. Optional extras add structural **diffing**, file **watching**, **overlay** loading, and async I/O.

For the design rationale and a feature overview, see the [README](https://github.com/kvdpxne/configra/blob/main/README.md).

## Where to start

|                       I want to…                       |                Go to                |
|:------------------------------------------------------:|:-----------------------------------:|
| Install Configra and add it to my build                | Installation                        |
| Load and read a configuration file                     | Quick Start · Loading Strategies    |
| Understand how ConfigFile and the node graph work      | ConfigFile · Node Types             |
| Define a custom type (e.g. Duration, Path)             | PropertyKey & PropertyCodec         |
| Declare defaults and validation rules                  | Schemas                             |
| Build a configuration programmatically                 | Building Configs                    |
| Tune INI dialect behaviour (case, duplicates, quoting) | INI Reference · Options             |
| Work with .properties files                            | Properties Reference                |
| Add a new file format                                  | Custom Formats (SPI)                |
| Detect changes between two configuration states        | Diffing                             |
| React to edits on disk                                 | Watching                            |
| Resolve ${…} references in values                      | Interpolation                       |
| Look up an exception I just hit                        | Exception Reference                 |
| Check what is thread-safe                              | Threading Model                     |
| Build Configra from source or contribute               | Building from Source · Contributing |

## Version

These docs describe **Configra 0.1.x** (JDK 25). Behaviour added or changed after the 0.1.0 release is annotated per page with a _since_ note.

## Project links

- **README** — [README.md](https://github.com/kvdpxne/configra/blob/main/README.md)
- **License** — [MIT](https://github.com/kvdpxne/configra/blob/main/LICENSE)
- **Issues** — [../configra/issues](https://github.com/kvdpxne/configra/issues)
- **Discussions** — [../configra/discussions](https://github.com/kvdpxne/configra/discussions)
- **Wiki** — [../configra/wiki](https://github.com/kvdpxne/configra/wiki)