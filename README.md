# libsmpte2094_50

This is not an officially supported Google product. This project is not
eligible for the [Google Open Source Software Vulnerability Rewards
Program](https://bughunters.google.com/open-source-security).

This project includes utilities to use the SMPTE 2094-50 specification.

## Build instructions

Just clone and use CMake to build. You need
[Cargo](https://doc.rust-lang.org/cargo/) on your path.

```sh
git clone https://github.com/webmproject/libsmpte2094-50.git
cmake -S libsmpte2094-50 -B libsmpte2094-50/build
cmake --build libsmpte2094-50/build --config Release --parallel
```

## Formatting

The `rust_lib` directory contains a `rustfmt.toml` file configured with unstable nightly options (such as `wrap_comments` and `style_edition`). To format the Rust library from the repository root, you must run `rustfmt` via a nightly toolchain or with unstable features enabled:

```sh
# Using a nightly toolchain
cargo +nightly fmt --manifest-path rust_lib/Cargo.toml

# Or by explicitly enabling unstable features
cargo fmt --manifest-path rust_lib/Cargo.toml -- --unstable-features
```

## Release instructions

Run the `cargo` commands below from the repository root (or `cd rust_lib` and omit `--manifest-path rust_lib/Cargo.toml`).

1. (Optional) Upgrade dependencies in `rust_lib/Cargo.toml`. As a one-time setup, install `cargo-edit` with `cargo install cargo-edit --locked` (avoid `apt-get install cargo-edit`, which may install an outdated version without HTTPS support), then run:

   ```sh
   cargo upgrade --incompatible --manifest-path rust_lib/Cargo.toml
   ```

2. Bump `version` in `rust_lib/Cargo.toml`, commit the changes, verify tests and packaging pass (`cargo publish --dry-run --manifest-path rust_lib/Cargo.toml`), and merge the PR to `main`.

3. Create a git tag / release on GitHub from the merged commit.

4. Ensure you are an owner on <https://crates.io/crates/libsmpte2094-50>, authenticated with `cargo login`, and checked out on the tagged commit, then publish:

   ```sh
   cargo publish --manifest-path rust_lib/Cargo.toml
   ```

> **Note:** If `cargo publish` fails with `The path "refs/heads/.invalid" to a symbolic reference within a ref file is invalid`, Cargo does not yet support Git's `reftable` ref format ([cargo#15184](https://github.com/rust-lang/cargo/issues/15184)). Convert your local repository first with:
>
> ```sh
> git refs migrate --ref-format=files
> ```
