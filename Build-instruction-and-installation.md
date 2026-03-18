We try to make the build process for all supported platforms very simple, just use the build script to automate this process.

## Repository cloning and submodules updates

```
git clone git@github.com:binarly-io/efiXplorer.git
cd efiXplorer
git submodule update --init
```

## Build script

```
./build.py
Usage: build.py [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  build-all     Build plugin and loader.
  build-loader  Build loader.
  build-plugin  Build plugin.
```

Example of build process:

```bash
# build only plugin
./build.py build-plugin third_party/idasdk/src
```

```bash
# build only loader
./build.py build-loader third_party/idasdk/src
```

```bash
# build plugin and loader
./build.py build-all third_party/idasdk/src
```

## Compilation with cmake

```bash
cmake -S . -B build -DIdaSdk_DIR=third_party/idasdk/src -DHexRaysSdk_ROOT_DIR=third_party/idasdk/src
cmake --build build --config Release
```

> [!NOTE]
> In the case of `idasdk90` (beta 4 and above), `hexrays.hpp` is in `idasdk90/include`,
> so `/path/to/hexrays_sdk` should be the same as `/path/to/idasdk`.

## Installation

- copy compiled binaries of `efiXplorer` and `guids` directory to `<ida-dir>/plugins`
- copy compiled binaries of `efiXloader` to `<ida-dir>/loaders`

> [!NOTE]
> When installing efiXplorer for IDA 9.0, only one library file should be used, e.g.:
> `ln -s $(pwd)/efiXplorer/build/efiXplorer64.dylib ~/.idapro/plugins/efiXplorer.dylib`

Alternatively, it can be installed with [ida-hcli](https://github.com/HexRaysSA/ida-hcli):

```bash
hcli plugin install https://github.com/rehints/efixplorer
```
