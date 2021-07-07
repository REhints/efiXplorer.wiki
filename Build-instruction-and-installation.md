We try to make the build process for all supported platforms very simple, just use the build script to automate this process.

## Build script

```
./build.py
Usage: build.py [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  build-loader
  build-plugin
```

Example of build process:

```bash
./build.py build-plugin "/path/to/idasdk"
```

## Compilation with cmake

```
mkdir build
cd build
cmake .. -DIdaSdk_ROOT_DIR="/path/to/idasdk"
cmake --build . --config Release
```

## efiXloader compilation and installation

### Manually

The common steps are next.

```bash
cd efiXloader
mkdir build
cd build
cmake .. -DIdaSdk_ROOT_DIR="/path/to/idasdk"
cmake --build . --config Release
```

### With build script

```bash
./build.py build-loader "/path/to/idasdk"
```

# Installation

## efiXplorer

Copy compiled binaries of `efiXplorer` plugin and `guids` directory to `<IDA_DIR>/plugins`. Enjoy!

You can also use the `--copy` option in the build script.

## efiXloader

Copy `builds/efiXloader64.dll` to `<IDA_DIR>/loaders`.
