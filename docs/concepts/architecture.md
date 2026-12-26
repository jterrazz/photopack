# One library decides, one command prints

Follow one photo through the engine and you know where every rule lives. All of them
are in a library, `photopack-core`. The `photopack` command only reads your arguments
and prints the result.

## One photo, from your folder to the archive

`IMG_4021.HEIC` sits in `~/iCloud`, and its JPEG export in `~/Photos`. You added both
folders, and you run `photopack scan`, then `photopack pack ~/PhotoArchive`.

```text
~/iCloud and ~/Photos
        │
        ▼
  scan    read bytes and EXIF,
          then hash the images
        │
        ▼
  match   the two files are
          one photo

        │
        ▼
  rank    JPEG beats HEIC
        │
        ▼
  catalog remember all of it
        │
        ├──▶ pack: copy the JPEG
        └──▶ export: make a HEIC
```

1. **Scan** walks each folder and reads every photo it has not seen before.
2. **Match** compares the photos with each other and groups the copies.
   [Deduplication](deduplication.md) tells how.
3. **Rank** elects one version per group. [Source of truth](source-of-truth.md) gives
   the order.
4. **The catalog** keeps the result, so the next command does not start again.
   [Catalog](catalog.md) shows what is in it.
5. **Pack** and **export** write the elected photos out.
   [Pack and export](pack-and-export.md) compares the two.

## Two crates, so another app can use the rules

| Crate            | What it does                                                 |
| ---------------- | ------------------------------------------------------------ |
| `photopack-core` | Every rule: catalog, matching, election, pack, export        |
| `photopack-cli`  | The `photopack` command: reads arguments with `clap`, prints |

Everything public goes through one struct, `Vault`, in `crates/core/src/lib.rs`. The
command and the end-to-end tests use that same door, so a test exercises what you run.

A macOS app is written against a C
library named `photopack-ffi`. That crate is not in this workspace yet, so the app
cannot be linked today.

## The rules the code keeps

- **A source folder is only read.** These are your originals. No step changes or
  deletes a file there, unless the folder is also the pack.
- **Work already done is skipped.** Scan, pack and export each pass over what has not
  changed, so running one again is cheap.
- **Database writes stay on one thread.** `rusqlite::Connection` is not `Sync`.
  `rayon` collects results in parallel, then one thread writes them.
- **Errors have a type in the core, a message in the command.** The core uses
  `thiserror`, the command `anyhow`.

## Why a scan is fast

- **An image is decoded once.** Four identical files share a SHA-256, so only one of
  them is opened as a picture.
- **A JPEG is decoded to gray.** The hash needs no color, so color is never computed.
- **Exact matching borrows the stored SHA-256 values.** Only the matching ID lists
  survive into the next phase. The hash table is released before EXIF grouping.
- **The photo index is built once per matching run.** EXIF validation, visual matching,
  group merging and orphan attachment share one lookup from catalog ID to photo. Each
  EXIF group still compares only its own members.
- **Comparing is a search, not a sweep.** A BK-tree finds the near neighbors of a
  photo without trying every pair.
- **Memory stays flat.** SHA-256 reads a file through a 64 KB buffer, whatever its
  size.
- **Writes are grouped.** One transaction holds all the photos of a folder.
- **Unchanged files are found in one query.** The scan asks for every modification time
  of a folder at once, and an index answers.

## Rejected alternatives

| Part            | Chosen         | Left aside           | Why                                                                                       |
| --------------- | -------------- | -------------------- | ----------------------------------------------------------------------------------------- |
| Language        | Rust           | Go                   | No native FFI to Apple's frameworks, garbage collection pauses                            |
| Language        | Rust           | C++                  | Less safe, and dependencies are harder to manage                                          |
| Database        | SQLite         | PostgreSQL           | Needs a server, which a desktop tool cannot ask for                                       |
| Database        | SQLite         | JSON files           | Too slow to query with thousands of photos                                                |
| Images          | `image`        | ImageMagick bindings | Heavy, and awkward to compile on several systems                                          |
| Perceptual hash | written here   | `img_hash`           | Hides the decoding step ([ADR-001](../decisions/001-custom-ahash-dhash-over-img-hash.md)) |
| EXIF            | `kamadak-exif` | `rexif`              | Reads fewer formats                                                                       |
| HEIC            | `sips`         | `libheif-rs`         | `sips` is already on every Mac                                                            |

Writing the hash here also made a second rule possible: a photo is always decoded at
full size. [ADR-002](../decisions/002-full-resolution-decode-no-dct-scaling.md) tells
why.

## Next

- [Deduplication](deduplication.md) opens the step that makes photopack useful.
- [Crates and source files](../reference/crates.md) says which file holds what.
- [Develop](../guides/develop.md) gets the engine built on your machine.
