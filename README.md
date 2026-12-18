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

The release page provides the official x86-64 ISO. Use the full download
link, or join the numbered parts and check the hash before writing a USB drive.
The `iso-v*` job checks the original digest and the reassembled image.

For an existing Linux system, use the
[base release](https://github.com/Crown-OS/crownos/releases) and
[profile guide](https://github.com/Crown-OS/crownos/blob/main/platforms/README.md).

Licensed under [Apache 2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT).
