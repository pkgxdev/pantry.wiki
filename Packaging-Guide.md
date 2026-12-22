# Tips

- Consider the build a black box (as much as possible)
    - Only change inputs (configure args)
    - If it does things wrong that can’t be changed with inputs modify the outputs
    - Don’t mess with the innards
    - Rationale: the maintainer will update the innards and your hacks will break
    - Rationale: we don’t know much about the innards: changes will have unforeseen consequences


# Before you write the recipe

Read how others package it: nixpkgs, homebrew-core, Arch (official or AUR), Debian. You'll learn the configure flags, patches and dependencies upstream really needs, even when their recipe can't be copied.

# What to ship

Ship what upstream builds, and list the programs in `provides:`. If you have to leave something out, say why in a comment.

# Tests

* Make the program do something. `--version` passes on many broken bottles.
* For a library, compile, link and run a small program against it.
* Keep output visible: `tee`, then `grep`.

# Small things

* libtool `.la` files in `lib/` are removed for you.
* A version range has no spaces: `>=12.3<12.4`.
