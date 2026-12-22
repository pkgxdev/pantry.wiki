# Specifics

Notes per language. For failures, see [Troubleshooting](./Troubleshooting), and for CMake, [cmake](./cmake).

## Go

* Projects with several programs usually have a `cmd/` directory, one folder each. Build all of them.
* Set the version with `-ldflags`, for example `-X main.version={{version}}`.

## Rust

* Use `rust-lang.org/rustup` when the project pins a toolchain in `rust-toolchain.toml`, and `rust-lang.org` otherwise.

## Python

* Use `bkpyvenv stage` and `bkpyvenv seal` to make a self-contained virtualenv. `projects/github.com/essembeh/gnome-extensions-cli` is a short example with poetry.

## Old major versions

When other recipes still need an old major, or its build differs a lot, give it its own recipe, as in `gnu.org/gcc/v8` and `openjdk.org/v8`. A small difference only needs an `if:` on the script step.
