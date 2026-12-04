# Contributing to tpt-dsp

Thanks for your interest in improving `tpt-dsp`! Contributions are accepted
**through GitHub issues only**. Pull requests are not accepted. Open an issue
to report a bug, request a feature, or propose a change, and the maintainers
will take it from there. The conventions below describe the standards any
proposed change must meet.

## Ground rules

- **Real-time safety is non-negotiable.** Processing hot paths (anything
  named `process`, `tick`, `render`, `convolve`, `fft`, etc.) must never
  allocate, lock or perform syscalls. Pass buffers in from the caller, or
  allocate them once in a struct's constructor.
- **`no_std` for `tpt-dsp-core`.** Any change to `tpt-dsp-core` must keep
  `--no-default-features` building, and must keep the `thumbv7em-none-eabihf`
  check green. Gated (`#[cfg(feature = "alloc")]` / `std`) code is fine.
- **License hygiene.** The project is strictly MIT / Apache-2.0. `cargo-deny`
  blocks GPL/LGPL/AGPL and unlicensed dependencies. Do not add copyleft
  crates.
- **Zero-copy, zero-panic in the loop.** Use `assert!` only for genuine
  programming errors (e.g. buffer-too-small at construction). Avoid panic
  paths on the hot path.

## Workflow

1. Search the existing issues to check whether your bug, feature or idea is
   already tracked.
2. Open a new issue describing the *why* and the *what*. For bugs, include
   steps to reproduce, the expected behaviour and the actual behaviour.
3. Discussion and any implementation happen in the issue. Pull requests are
   not accepted.

## Local checks

Maintainers run these before merging any change:

```sh
cargo fmt   --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test  --workspace --all-features
cargo deny  check
```

Cross-compilation sanity (no default features for `core`):

```sh
cargo build -p tpt-dsp-core --no-default-features
cargo check -p tpt-dsp-core --target thumbv7em-none-eabihf --no-default-features
cargo check -p tpt-dsp-core -p tpt-dsp-audio --target wasm32-unknown-unknown
```

## Commit messages

- Use present tense, imperative mood: `fix spsc disconnect after producer drop`.
- Keep the subject under 72 characters.
- Reference issues where relevant.

## Adding a dependency

- Prefer `workspace.dependencies` in the root `Cargo.toml`.
- Confirm it is license-compatible (`cargo deny check`).
- Prefer crates that are `no_std`-friendly or feature-gate them.

## Code style

- `cargo fmt` is the source of truth — do not hand-format.
- Prefer iterators over index loops where it stays readable.
- Public APIs should be documented with at least one example where the
  behaviour is non-obvious.

## License

By contributing you agree that your contributions are licensed under the
MIT / Apache-2.0 dual license, matching the rest of the project.
