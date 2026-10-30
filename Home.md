# quicdrop

Peer-to-peer file transfer on your local network, over QUIC instead of HTTP. One stream per
file, resumable, with mDNS discovery.

```
$ qd receive
qd receiving as "laptop" (4d915ba1) on 192.168.1.42:53320

$ qd send photos --to laptop
  ok      photos/IMG_4021.jpg (4.20 MiB)
  ok      photos/2024/beach.jpg (3.98 MiB)
sent 2 / 2 files in 0.4s (20.4 MiB/s)
```

## Quick start

```bash
cargo build --release
./target/release/qd receive          # on the receiving machine
./target/release/qd send <PATHS...> --to <PEER>
```

Rust 1.82+. Linux, macOS, Windows.

## Pages

| Page | Covers |
| --- | --- |
| [Installation](Installation) | Building from source, release artifacts, AUR, Flatpak |
| [Usage](Usage) | CLI commands, desktop app, state directory |
| [Protocol](Protocol) | QUIC setup, frames, chunk transfer, discovery |
| [Security](Security) | Identity, pinning, approval, path handling |
| [Development](Development) | Repository layout, `just` recipes, verification, release tags |

Source, issues and releases: <https://github.com/mrrizkin/quicdrop>.
