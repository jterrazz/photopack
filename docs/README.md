# Documentation map

Every page of the manual, by what you came to do. New here? The
[README](../README.md) shows photopack at work in two minutes.

## Do something

- [Develop](guides/develop.md): build the engine, find the file to change, and know
  what goes with the change.
- [Test](guides/test.md): what each suite proves, and how the test photos are made.

## Understand

- [Architecture](concepts/architecture.md): follow one photo from your folder to the
  archive.
- [Deduplication](concepts/deduplication.md): how a HEIC and a JPEG are recognized as
  the same photo.
- [Source of truth](concepts/source-of-truth.md): which copy wins, and why.
- [Pack and export](concepts/pack-and-export.md): the archive you keep, and the small
  library you can make again.
- [Catalog](concepts/catalog.md): the one file where the engine remembers everything.

## Look up

- [Commands](reference/cli.md): each command, and what it promises.
- [Formats](reference/formats.md): what is read, and how each format is compared.
- [Matching rules](reference/matching-rules.md): the thresholds, the confidence
  levels and the five phases, exactly.
- [Crates and source files](reference/crates.md): the dependencies, and where each
  part of the code lives.
- [Open questions](reference/open-questions.md): what is not decided or not built yet.

## Decisions

- [001](decisions/001-custom-ahash-dhash-over-img-hash.md): why the image hashes are
  computed here and not by a library.
- [002](decisions/002-full-resolution-decode-no-dct-scaling.md): why a photo is always
  decoded at full size.
- [003](decisions/003-pack-export-split-content-addressable.md): why pack and export
  are two commands.
