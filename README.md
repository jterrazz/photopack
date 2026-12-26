# photopack

Find every copy of the same photo, even across formats, and keep only the best
one. photopack is a command-line tool written in Rust.

## Why it exists

You take one photo at a birthday. A few years later it is in your
library as the iPhone's HEIC, as a JPEG you exported from Lightroom, and again on
a USB drive. You pay to store all three, and no longer know which one is the
original.

A tool that compares bytes sees three different files. photopack also reads when
and with which camera a photo was taken, and what it looks like. It finds that
the three are one photo, picks the best version, and leaves your folders exactly
as they were.

## How it works

You name the folders. photopack remembers what it finds in one catalog file, then
writes a clean copy where you ask.

```text
your folders (only ever read)
        │
        ▼
   scan: find the copies,
   elect the best of each
        │
        ├──▶ pack: the best
        │    originals, untouched
        │
        └──▶ export: the same
             photos as small HEIC
```

- **The match** uses three signals, because each one misses what another sees.
  [How two files are judged to be one photo](docs/concepts/deduplication.md).
- **The best version** is decided by format, then size, then age.
  [How the winner is elected](docs/concepts/source-of-truth.md).
- **The two outputs** have opposite jobs: one to keep, one to regenerate.
  [Pack and export](docs/concepts/pack-and-export.md).

It reads CR2, CR3, NEF, ARW, ORF, RAF, RW2, DNG, TIFF, PNG, JPEG, HEIC and WebP.
`export` needs macOS, because it uses Apple's own converter.

## Try it

You need Rust, and CMake with a C compiler to build the JPEG decoder.

```bash
git clone https://github.com/jterrazz/photopack.git
cd photopack
cargo install --locked --path crates/cli
```

Then point it at your photos:

```bash
photopack add ~/Photos      # as many folders as you like
photopack scan              # index them, find the copies
photopack status            # what it found
photopack ls --dupes        # each group of copies
```

The scan names each folder, then ends:

```text
  Scanning Photos (1200 files)

  Scan complete.
```

Happy with the groups? Write the results. The destination folders must exist.

```bash
mkdir -p ~/PhotoArchive ~/SmallPhotos
photopack pack ~/PhotoArchive
photopack export ~/SmallPhotos --quality 85   # macOS
```

## Find your way

| You want to                         | Read                                            |
| ----------------------------------- | ----------------------------------------------- |
| Look up a command                   | [Commands](docs/reference/cli.md)               |
| Follow one photo through the engine | [Architecture](docs/concepts/architecture.md)   |
| Know why two photos were grouped    | [Deduplication](docs/concepts/deduplication.md) |
| Build it and change it              | [Develop](docs/guides/develop.md)               |
| See every page                      | [The map](docs/README.md)                       |
