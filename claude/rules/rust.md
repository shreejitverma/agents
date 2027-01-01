---
paths:
  - "**/*.rs"
  - "**/Cargo.toml"
  - "**/rust-toolchain.toml"
  - "**/deny.toml"
  - "**/clippy.toml"
---

# Rust files

- Load the `rust-engineering` skill before writing or reviewing Rust; the repo's `Cargo.toml` lints, `rust-toolchain.toml`, and CI workflow win where they differ.
- Check while working with `cargo clippy -p <crate> --all-targets`, and test the crate you changed first with `cargo test -p <crate>`.
- Before calling Rust work done, run what the repo's CI runs; by default `cargo fmt --all --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo test --workspace --locked`, and `cargo deny check` when there is a `deny.toml`.
- Run the tests of any `unsafe` code under Miri (`cargo +nightly miri test -p <crate>`), or say it was not run and why.
- Never silence the compiler or Clippy to get green: no blanket `#[allow]`, no stray `unwrap`, no `clone` that only hides an ownership problem. A justified `#[expect(lint, reason = "...")]` is fine.
- Do not change the pinned toolchain, edition, or `rust-version`, and do not add a dependency, without saying why.
- Performance claims go through the `perf-loop` skill on a release build.
- Delegate a fresh-context review to the `rust-reviewer` subagent, and a failing build to `rust-build-resolver`.
- A missing cargo tool, component, or target is installed by `rust-setup`.
