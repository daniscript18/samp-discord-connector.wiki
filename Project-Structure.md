# Project Structure

## Root

- `CMakeLists.txt`: top-level build, Conan dependency setup, platform flags, and subdirectories.
- `discord-connector.inc.in`: Pawn include template generated into `build/artifact/pawno/include/discord-connector.inc`.
- `README.md`: quick build and packaging instructions.
- `.github/workflows/build.yml`: Windows and Linux release packaging workflow.

## Source

- `src/main.cpp`: SA-MP plugin entry points, open.mp component entry point, configuration loading, native registration.
- `src/natives.cpp` and `src/natives.hpp`: Pawn native implementations and declarations.
- `src/Bot.*`, `src/Guild.*`, `src/Channel.*`, `src/Message.*`, `src/User.*`, `src/Role.*`: Discord object models and API behavior.
- `src/Http.*` and `src/WebSocket.*`: Discord REST and gateway communication.
- `src/Command.*` and `src/CommandInteraction.*`: slash command and interaction support.
- `src/Embed.*` and `src/Emoji.*`: embed and reaction helper objects.

## Libraries

- `libs/log-core`: logging helper plugin/library built as `log-core2`.
- `libs/omp-sdk`: bundled open.mp SDK integration.
- `libs/sdk`: SA-MP SDK files.
- `libs/cmake-conan`: Conan 1 CMake integration.
- `libs/json`, `libs/date`, `libs/fmt`: bundled or supporting third-party code.

## Build artifacts

The project writes distributable files under:

```text
build/artifact
```

Expected package layout:

```text
build/artifact/plugins/discord-connector.dll
build/artifact/plugins/discord-connector.so
build/artifact/log-core2.dll
build/artifact/log-core2.so
build/artifact/pawno/include/discord-connector.inc
build/artifact/LICENSE
```
