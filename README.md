# rust-template

Cargo-generate template for Rust projects with standardized CI.

## Usage

```bash
cargo generate natepiano/rust-template --name my-project
```

### Options

| Flag | Effect |
|------|--------|
| `--bin` (default) | Binary crate with `main.rs` |
| `--lib` | Library crate with `lib.rs` |
| `--define bevy=false` | Omit Bevy CI support |
| `--define workspace_member=true` | Generate a crate that uses the host workspace's CI and Rust toolchain |

## What you get

- GitHub Actions CI: formatting, taplo, clippy, build, nextest, cargo-mend
- Dual MIT/Apache-2.0 license
- Changelog

## CI toolchains

Standalone projects pin Rust in `rust-toolchain.toml`. The clippy, build, test and Mend jobs install that version.
The format job uses rustfmt from `nightly-2026-11-10` through `FMT_NIGHTLY`.
The Mend job installs `cargo-mend` 0.23.0 with `--locked`.
