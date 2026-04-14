# samp-discord-connector

Discord connector plugin for SA-MP and open.mp servers.

## Downloads

Automated Windows x86 builds are produced by GitHub Actions.

- Every run uploads a workflow artifact named `discord-connector-<version>-win32`.
- When a tag like `v0.3.6` is pushed, the workflow creates or updates the matching GitHub Release and attaches `discord-connector-<version>-win32.zip`.

The zip contains:

- `plugins/discord-connector.dll`
- `log-core2.dll`
- `pawno/include/discord-connector.inc`
- `LICENSE`

## Windows build

Use a 32-bit toolchain. The plugin is built as x86.

Requirements:

- Git
- Visual Studio Build Tools with the C++ x86/x64 toolset
- Python
- Conan 1.x
- CMake 3.x

Install Conan 1.x and CMake 3.x if needed:

```powershell
python -m pip install --user "conan<2" "cmake<4"
```

If the installed scripts are not on PATH:

```powershell
$scripts = "$env:APPDATA\Python\Python312\Scripts"
$env:PATH = "$scripts;$env:PATH"
```

Configure and build:

```powershell
cmake -S . -B build -G "Visual Studio 15 2017" -A Win32 -DCMAKE_CONFIGURATION_TYPES=Release -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Outputs:

- `build/artifact/plugins/discord-connector.dll`
- `build/artifact/log-core2.dll`
- `build/artifact/pawno/include/discord-connector.inc`

## Creating a release

Create and push a version tag:

```powershell
git tag v0.3.6
git push origin v0.3.6
```

GitHub Actions will build the Windows package, create the release for that tag if it does not exist, and upload the zip.
