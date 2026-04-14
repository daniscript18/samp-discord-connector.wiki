# Troubleshooting

## Conan 2 errors

Use Conan 1.x:

```bash
python -m pip install "conan<2"
```

The project uses Conan 1 integration through `libs/cmake-conan/conan.cmake`.

## CMake 4 errors

Use CMake 3.x:

```bash
python -m pip install "cmake<4"
```

Some Conan 1 recipes used here are not compatible with CMake 4 behavior.

## Linux 32-bit link errors

Install multilib packages and configure with `-m32` for compile and link flags:

```bash
sudo apt-get install -y gcc-multilib g++-multilib
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS="-m32" \
  -DCMAKE_CXX_FLAGS="-m32" \
  -DCMAKE_EXE_LINKER_FLAGS="-m32" \
  -DCMAKE_SHARED_LINKER_FLAGS="-m32" \
  -DCMAKE_MODULE_LINKER_FLAGS="-m32"
```

## `yaml-cpp/0.9.0` not found

The project uses `yaml-cpp/0.6.3` because `yaml-cpp/0.9.0` was not available from ConanCenter in the tested Conan 1 setup.

## Plugin loads but Discord does not connect

Check:

- `DCC_BOT_TOKEN` or the matching config key is set.
- The bot token is valid.
- The bot is in the target Discord guild.
- Required intents are enabled in the Discord Developer Portal.

## Release is not created

Releases are only created for tags matching:

```text
v*.*.*
```

Example:

```bash
git tag v0.3.6
git push origin v0.3.6
```
