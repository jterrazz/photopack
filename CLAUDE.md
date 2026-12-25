# Agent brief: photopack

**Read [the constitution](CONSTITUTION.md) first.** It says what the maintainer expects of this project, and it wins
over the code and every other page. Never edit it: when a task goes against it, stop and ask.

A Rust workspace that deduplicates a photo library across formats, elects
the best version of each photo, and writes it out twice: a lossless archive
and a compressed HEIC library. This file routes into `docs/`; it does not
restate it.

## Mental model

- Two crates. `photopack-core` holds every rule and is portable;
  `photopack-cli` is a `clap` wrapper that prints. Nothing decides in the
  CLI.
- One entry point. Everything public goes through the `Vault` struct in
  `crates/core/src/lib.rs`.
- Three signals decide identity (SHA-256, EXIF, perceptual hash), and five
  ordered phases combine them. A change to matching is a change to that
  pipeline, not to a heuristic somewhere.
- The catalog is the state. A single SQLite file, versioned and migrated;
  sources on disk are read and never written.

## Where knowledge lives

The corpus is `docs/`, mapped by [docs/README.md](docs/README.md). Link into
it; never duplicate it here.

| Working on                                   | Read                               |
| -------------------------------------------- | ---------------------------------- |
| The two crates, the path of one photo        | `docs/concepts/architecture.md`    |
| Dependencies, which file holds what          | `docs/reference/crates.md`         |
| The toolchain, the gates, what a change owes | `docs/guides/develop.md`           |
| Test layers, the count, e2e fixtures         | `docs/guides/test.md`              |
| Schema, indexes, migrations, batching        | `docs/concepts/catalog.md`         |
| How matching works, and why                  | `docs/concepts/deduplication.md`   |
| Thresholds, confidence, the five phases      | `docs/reference/matching-rules.md` |
| Which version of a photo wins                | `docs/concepts/source-of-truth.md` |
| Which formats are scanned or hashed          | `docs/reference/formats.md`        |
| `pack`, `export`, HEIC and `sips`            | `docs/concepts/pack-and-export.md` |
| Command surface and its invariants           | `docs/reference/cli.md`            |
| What is not built or not decided             | `docs/reference/open-questions.md` |
| Why a choice was made                        | `docs/decisions/`                  |

## Commands

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace
cargo fmt --all
```

## Standing rules

What a change owes (a test in the same commit, the `PHASH_VERSION` bump,
the ban on DCT-scaled decode, a migration for a schema change, the page
kept in sync) is `docs/guides/develop.md` § "What goes with a change".
