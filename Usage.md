# Usage

## CLI

```bash
qd receive [--out DIR] [--policy ask|auto|deny]
qd peers [--timeout 4s]
qd send <PATHS...> --to <PEER> [-j 4]
qd trust [add <ID> | rm <ID> | list]
qd id
```

`--to` takes a device name, device id prefix, IP, or `ip:port`. Sending by address skips
discovery and certificate pinning.

Folders are walked recursively; symlinks are skipped, relative paths are recreated on the
receiver, and an existing file becomes `name (1).ext`.

## State

State lives in `~/.config/quicdrop` (override with `QD_CONFIG_DIR`):

- identity
- `name.txt`
- `trusted.json`

Incoming offers from unknown devices prompt on the terminal, or are rejected when there is no
terminal. Deleting the directory creates a new device.

## Desktop app

```bash
cargo run --manifest-path apps/desktop/Cargo.toml
```

It embeds the daemon (`quicdropd`, loopback API on port 53319) and serves a static `ui/`.
