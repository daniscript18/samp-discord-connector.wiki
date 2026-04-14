# Build and Releases

## GitHub Actions

The `Build` workflow runs on:

- manual dispatch
- pushes to `main`
- pull requests to `main`
- tags matching `v*.*.*`

It builds two release packages:

- Windows x86 on `windows-2022`
- Linux i386 on `ubuntu-22.04`

Both jobs compile with Conan 1.x and CMake 3.x because the project still uses Conan 1 integration through `libs/cmake-conan/conan.cmake`.

## Release assets

Workflow artifacts and release assets use these names:

```text
discord-connector-<tag-or-commit>-win32.zip
discord-connector-<tag-or-commit>-linux-i386.zip
```

Windows package contents:

- `plugins/discord-connector.dll`
- `log-core2.dll`
- `pawno/include/discord-connector.inc`
- `LICENSE`

Linux package contents:

- `plugins/discord-connector.so`
- `log-core2.so`
- `pawno/include/discord-connector.inc`
- `LICENSE`

## Publishing a release

Push a version tag:

```powershell
git tag v0.3.6
git push origin v0.3.6
```

The release job waits for both build jobs, downloads both zips, then creates or updates the GitHub Release for the tag.

## Local Windows build

Use a 32-bit MSVC toolchain:

```powershell
python -m pip install --user "conan<2" "cmake<4"
cmake -S . -B build -G "Visual Studio 15 2017" -A Win32 -DCMAKE_CONFIGURATION_TYPES=Release -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

## Local Linux build

Use a 32-bit Linux toolchain:

```bash
sudo apt-get update
sudo apt-get install -y gcc-multilib g++-multilib zip
python -m pip install --user "conan<2" "cmake<4"

cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS="-m32" \
  -DCMAKE_CXX_FLAGS="-m32" \
  -DCMAKE_EXE_LINKER_FLAGS="-m32" \
  -DCMAKE_SHARED_LINKER_FLAGS="-m32" \
  -DCMAKE_MODULE_LINKER_FLAGS="-m32"
cmake --build build -j"$(nproc)"
```

The project asks Conan for x86 dependencies, so the compiler and linker flags must also target 32-bit.
