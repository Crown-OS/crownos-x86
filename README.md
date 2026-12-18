# CrownOS for x86-64 Linux

This repository supplies x86-64 build profiles for the
[CrownOS workspace](https://github.com/Crown-OS/crownos).
Use `x86-64` if you are unsure about CPU support. The other choices are
`x86-64-v2`, `x86-64-v3`, `x86-64-v4` and `znver1` through `znver5` for AMD
Zen 1 through 5. The assistant checks the Linux CPU flags and AMD model
before it installs a tuned profile.

`platform.toml` selects the CPU. `config/build.patch` keeps leaf frame
pointers and enables `-fno-plt`. `config/exclude-packages.list` leaves the
current boot manager in place.

Each `profiles-v*` release mirrors all 16 verified archives from the base.
Extract one archive and run `./crown-migrate plan` as your usual user.
See the [user guide](https://github.com/Crown-OS/crownos/blob/main/platforms/README.md)
and [build and release instructions](https://github.com/Crown-OS/crownos/blob/main/docs/platforms.md).

Licensed under [Apache 2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT).
