# CMake

## Debugging

* `-DCMAKE_VERBOSE_MAKEFILE=ON` prints every compile and link command. Add it first.
* `-DCMAKE_FIND_DEBUG_MODE=ON` prints every `find_package` and `find_library` lookup.
* `--trace-expand` prints every line CMake runs. Send it to a file.

## `Compatibility with CMake < 3.5 has been removed`

CMake 4 dropped it. Without patching upstream:

```yaml
build:
  env:
    CMAKE_POLICY_VERSION_MINIMUM: "3.5"
```

## It picks the wrong library

`find_package` doesn't read `PKG_CONFIG_PATH`. Point it at the dependency with `-DCMAKE_PREFIX_PATH={{deps.example.org.prefix}}`, or the package's own hint such as `OPENSSL_ROOT_DIR`.

## `-DCMAKE_CXX_STANDARD` is ignored

A `set(CMAKE_CXX_STANDARD 17)` in the project's own `CMakeLists.txt` wins over your `-D`. Patch that line.

## Building

```yaml
script:
  - cmake -S . -B build $ARGS
  - cmake --build build --parallel {{hw.concurrency}}
  - cmake --install build
env:
  ARGS:
    - -DCMAKE_INSTALL_PREFIX={{prefix}}
    - -DCMAKE_BUILD_TYPE=Release
```

Without `CMAKE_INSTALL_PREFIX`, CMake installs to `/usr/local` and nothing ends up in the bottle.

## RPATH

`brewkit` rewrites RPATHs after the install. If a library still isn't found, pass `-DCMAKE_INSTALL_RPATH={{prefix}}/lib`. It's a CMake variable, not an environment variable.
