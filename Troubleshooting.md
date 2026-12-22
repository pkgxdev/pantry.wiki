# Troubleshooting

Build and test with `bk build <pkg>` and `bk test <pkg>`. On a Mac, `bk docker build <pkg>` and `bk docker test <pkg>` do the same for linux. That image is newer than CI's build container, so a failure caused by an old libstdc++ or glibc may not reproduce.

The build script is written to `builds/<project>-<version>.sh`. Read it to see exactly what ran, and in what environment. If you delete a `builds/` directory by hand, rebuild with `bk build -C`.

## Before anything else

1. Read upstream's build docs for tools you haven't declared.
2. Read how others package it (nixpkgs, homebrew-core, Arch, Debian). Their flags and patches usually answer what upstream really needs.

## C and C++

Most C and C++ builds here expect `clang`. Where a build picks something else, `CC=clang` and `CXX=clang++` are usually enough. CMake has [its own page](./cmake).

### `GLIBCXX_3.4.x not found` when the program runs

Add `gnu.org/gcc/libstdcxx` to the linux `dependencies`, at the same major as the compiler you built with. For a standalone tool, linking with `-static-libstdc++ -static-libgcc` also works.

### Undefined symbols from `abseil`, or another C++ library built with GCC

clang 18 and newer name some templates differently from GCC. Add `-fclang-abi-compat=17` to the linux `CXXFLAGS`. Don't reach for `-Wl,--allow-shlib-undefined`: the link succeeds, and users get the missing symbols.

### `cannot guess build type` on linux/aarch64

The tarball's `config.guess` predates aarch64. Run `autoreconf -fi`, or copy in current `config.guess` and `config.sub`.

## Go

### `cannot find section '.dynamic'` during the linux fix-ups

A static binary has nothing to relocate. Build with `-buildmode=pie` on linux (most Go recipes here do), or set `build.skip: fix-patchelf` for a pure Go package.

## Rust

### `openssl-sys` can't find OpenSSL

Set `OPENSSL_DIR` to `{{deps.openssl.org.prefix}}`. A vendored CMake sub-build reads `OPENSSL_ROOT_DIR` instead.

## Install and test

### `cannot create directory` during install

`{{prefix}}` doesn't exist until something creates it: use `mkdir -p {{prefix}}/bin` or `install -D`.

### `... is not an explicit dependency!` in a test

The test ran that command through `pkgx`, which can pick a different build from the one you expect. Call your own binaries by full path, for example `{{prefix}}/bin/foo`.

### A test fails and the log says nothing

Don't pipe straight into `grep`, or redirect to a file. Use `cmd 2>&1 | tee out`, then `grep pattern out`.

## `versions:`

`versions: github:` honours `strip:` and `ignore:`, not `match:`. Write `ignore:` patterns against the version after stripping. To select with a regex, use `versions: url:` with `match:`.
