# Installation

## From source

```bash
cargo build --release
./target/release/qd --help
```

Rust 1.82 or newer. Builds on Linux, macOS and Windows.

## Release artifacts

From the [releases page](https://github.com/mrrizkin/quicdrop/releases):

| Asset | Contains |
| --- | --- |
| `quicdrop-<version>-{linux-x86_64,windows-x86_64,macos-universal}.tar.gz` | `qd` and `quicdropd`, no GUI |
| `quicdrop-desktop-<version>-{amd64.deb,x86_64.rpm,amd64.AppImage}` | desktop app, plus `qd` and `quicdropd` in `/usr/bin` |
| `quicdrop-desktop-<version>-x64-setup.exe`, `-universal.dmg` | desktop app only; use the tarball for `qd` |
| `quicdrop-<version>.flatpak` | desktop app, plus `qd` and `quicdropd` |

## Arch and derivatives

AUR recipes for `quicdrop-bin` (prebuilt) and `quicdrop` (built from source) live under
`packaging/aur`.

## Desktop dependencies

The desktop app links WebKitGTK. On Linux it needs `webkit2gtk-4.1`, `gtk+-3.0`,
`libsoup-3.0` and `javascriptcoregtk-4.1`.
