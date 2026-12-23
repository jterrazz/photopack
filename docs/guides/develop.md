# Change photopack

Build the two crates, find the file to open, and send a change with everything it needs.

## Before you start

You need Rust, CMake and a C compiler. The last two build the JPEG decoder,
`turbojpeg`.

## Build, change, check

1. **Build both crates.**

    ```bash
    cargo build --workspace
    ```

    The program is `.artifacts/cargo/debug/photopack`. `.cargo/config.toml` sends
    Cargo's output there and not to `target/`, so everything generated sits in one
    ignored folder.

2. **Try your change on a catalog of its own**, so your real one stays out of it.

    ```bash
    cargo run --bin photopack -- --catalog /tmp/try.db status
    ```

    You see an empty dashboard, with 0 photos.

3. **Run the checks.** No workflow runs them for you here, so a mistake you do not catch
   waits for the reviewer.

    ```bash
    cargo test --workspace
    cargo clippy --workspace
    cargo fmt --all --check
    ```

4. **Check the pages, the names and the secrets.** This needs Node, and nothing to
   install.

    ```bash
    npx --yes --package=@jterrazz/typescript -- typescript check
    ```

    It reads `studio.config.ts`, which declares the repository as `content`.

## Find where a change goes

A rule goes in `crates/core`, even a small one. `crates/cli` parses and prints. A rule
written there would be missing for every other program that uses the core.
[Crates and source files](../reference/crates.md#source-files) names each file.

## What goes with a change

| You change          | Send with it                                                          |
| ------------------- | --------------------------------------------------------------------- |
| Any behavior        | A [test](test.md), and the page that describes it, in the same commit |
| The image hash      | A higher `PHASH_VERSION`, or old and new hashes get compared          |
| The database schema | A [migration](../concepts/catalog.md#schema-versioning)               |

Do not decode a JPEG at reduced size to go faster. It was tried and reverted three times,
because a photo and its recompressed copy stop matching.
[ADR-002](../decisions/002-full-resolution-decode-no-dct-scaling.md) has the reason.

## Next

- [Test](test.md) shows where your test goes, and how to make photos for it.
- [Architecture](../concepts/architecture.md) follows one photo through the code.
