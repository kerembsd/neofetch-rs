# neofetch-rs

A standalone Rust port of [dylanaraps/neofetch](https://github.com/dylanaraps/neofetch) (11,592 lines of Bash), automatically transpiled with `bash2rust --standalone --migrate`.

## Features

- **Zero-bash runtime**: Self-contained Rust binary with an embedded runtime (`src/runtime.rs`) and minimal crate dependencies (`libc`, `regex`, `thiserror`).
- **CLI & config parity**: Supports `--version`, `--help`, `--stdout`, `--off --stdout`, `--config none`, user config sourcing (`~/.config/neofetch/config.conf`), and full-color ASCII art output.
- **Fast startup**: ~3.8x–4.1x faster startup on `--version` and `--help` compared to `/bin/bash` and Homebrew GNU Bash 5.3.

## Build & Run

```bash
cargo build --release
./target/release/neofetch
```

Common flags:

```bash
./target/release/neofetch --version
./target/release/neofetch --help
./target/release/neofetch --stdout --config none
./target/release/neofetch --off --stdout --config none
```

## Transpilation & Binary Footprint

| Metric | Value |
| :--- | :--- |
| Upstream Bash input (`neofetch`) | 11,592 lines |
| Generated Rust (`src/main.rs`) | 44,226 lines |
| Embedded runtime (`src/runtime.rs`) | 5,649 lines |
| Release binary (`target/release/neofetch`) | 4.1 MB (3.5 MB stripped) |
| Crate dependencies | `libc`, `regex`, `thiserror` |

## Benchmarks

Measured on macOS (Apple Silicon) comparing system `/bin/bash` (Bash 3.2), Homebrew `/opt/homebrew/bin/bash` (GNU Bash 5.3), and `target/release/neofetch`:

| Case | `/bin/bash` | `brew bash` | Rust (`neofetch-rs`) | vs `/bin/bash` | vs `brew bash` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `--version` | 31.3 ms | 34.0 ms | 8.2 ms | 3.80x | 4.13x |
| `--help` | 35.3 ms | 36.7 ms | 9.6 ms | 3.68x | 3.82x |
| `--stdout --config none` | 883.6 ms | 971.7 ms | 691.8 ms | 1.28x | 1.40x |
| `--config none` (ASCII) | 793.4 ms | 828.5 ms | 699.0 ms | 1.13x | 1.19x |

*Note: In full system-info mode (`--stdout --config none` and `--config none`), most wall-clock time is spent waiting on external macOS child processes (`sw_vers`, `sysctl`, `system_profiler`, `kmutil`, `brew`).*

## Attribution & License

Derived from [dylanaraps/neofetch](https://github.com/dylanaraps/neofetch), licensed under the MIT License (`Copyright (c) 2015-2021 Dylan Araps`). See [LICENSE](LICENSE).
