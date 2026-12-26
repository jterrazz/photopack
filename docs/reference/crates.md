# Crates and source files

What photopack is built with, and which file to open. Versions are in the `Cargo.toml` of
each crate.

## Dependencies

| Need          | Crate                  | Used for                                          |
| ------------- | ---------------------- | ------------------------------------------------- |
| Commands      | `clap`                 | Arguments and subcommands, by derive              |
| Progress      | `indicatif`            | The bars of scan, pack and export                 |
| Tables        | `comfy-table`          | The dashboard and the list of files               |
| Catalog       | `rusqlite` (`bundled`) | SQLite, with no system library to install         |
| Images        | `image` 0.25           | PNG, TIFF, WebP, and JPEG when `turbojpeg` cannot |
| JPEG          | `turbojpeg` 1.5        | libjpeg-turbo, an optional feature on by default  |
| Shrinking     | `fast_image_resize` 6  | The 9×8 image the hash is taken from              |
| SHA-256       | `sha2`                 | Identity of a file                                |
| EXIF          | `kamadak-exif`         | Date, camera, GPS, dimensions                     |
| Parallel work | `rayon`                | Hashing, copying, converting                      |
| Folders       | `walkdir`              | Walking a source, links followed                  |
| Dates         | `chrono`               | The `YYYY/MM/DD` folders of an export             |
| Serialization | `serde`                | The core's types, for another program to read     |
| Errors        | `thiserror`, `anyhow`  | The core, then the command                        |

`Cargo.lock` holds `zune-jpeg`, which `image` uses, at 0.5.12. Version 0.5.15 fills
the missing part of a truncated JPEG in another way, so the same damaged file gets another
hash. Moving it needs a higher `PHASH_VERSION`, and `cargo install` needs `--locked` to
keep it.

Two needs have no crate. The perceptual hashes are
[computed here](../decisions/001-custom-ahash-dhash-over-img-hash.md), and HEIC comes from
the macOS tool `sips`.

## Source files

### The core, `crates/core/src/`

| File                     | Holds                                              |
| ------------------------ | -------------------------------------------------- |
| `lib.rs`                 | `Vault`, the only public door, and `PHASH_VERSION` |
| `domain.rs`              | The types: photo, format, group, confidence, EXIF  |
| `error.rs`               | Every error, with its message                      |
| `scanner/mod.rs`         | The walk through a folder                          |
| `scanner/formats.rs`     | From an extension to a format                      |
| `hasher/mod.rs`          | SHA-256                                            |
| `hasher/perceptual.rs`   | aHash and dHash                                    |
| `exif.rs`                | Reading EXIF                                       |
| `matching/mod.rs`        | The five phases, the BK-tree, the merge            |
| `matching/confidence.rs` | The thresholds                                     |
| `ranking.rs`             | The election of the best copy                      |
| `catalog/mod.rs`         | Reading and writing the catalog                    |
| `catalog/schema.rs`      | Tables, indexes, migrations                        |
| `vault_save.rs`          | Pack                                               |
| `manifest.rs`            | The manifest inside the pack                       |
| `export.rs`              | HEIC, through `sips`                               |

The end-to-end tests are in `crates/core/tests/vault_e2e.rs`.

### The command, `crates/cli/src/`

| File                  | Holds                                                                         |
| --------------------- | ----------------------------------------------------------------------------- |
| `main.rs`             | The definition of every command                                               |
| `commands/sources.rs` | `add`, `rm`, `scan`                                                           |
| `commands/status.rs`  | `status`, with its figures computed apart from printing so they can be tested |
| `commands/ls.rs`      | `ls`                                                                          |
| `commands/pack.rs`    | `pack`                                                                        |
| `commands/export.rs`  | `export`                                                                      |
