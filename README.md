# neofetch-rs

A standalone Rust port of [dylanaraps/neofetch](https://github.com/dylanaraps/neofetch) (11,592 lines of Bash), automatically transpiled with `bash2rust --standalone --migrate`.

## Features

- **Zero-bash runtime**: Self-contained Rust binary with an embedded runtime (`src/runtime.rs`) and minimal crate dependencies (`libc`, `regex`, `thiserror`).
- **CLI & config parity**: Supports `--version`, `--help`, `--stdout`, `--config none`, user config sourcing (`~/.config/neofetch/config.conf`), and full-color ASCII art output.
- **Fast startup**: ~4x faster startup on `--version` and `--help` compared to GNU Bash.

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
```

## Benchmarks

Measured on macOS (Apple Silicon) comparing GNU Bash (`/opt/homebrew/bin/bash` running upstream `neofetch`) vs `target/release/neofetch`:

| Case | Bash mean | Rust mean | Speedup |
| :--- | ---: | ---: | ---: |
| `--version` | 30.2 ms | 7.4 ms | 4.08x |
| `--help` | 33.0 ms | 8.2 ms | 4.00x |
| `--stdout --config none` | 807.3 ms | 652.4 ms | 1.24x |
| `--config none` (ASCII) | 746.6 ms | 727.2 ms | 1.03x |

*Note: Most wall-clock time in full system-info mode is spent in external OS utilities (`system_profiler`, `kmutil`, `brew`).*

## Attribution & License

Derived from [dylanaraps/neofetch](https://github.com/dylanaraps/neofetch), licensed under the MIT License (`Copyright (c) 2015-2021 Dylan Araps`). See [LICENSE](LICENSE).
