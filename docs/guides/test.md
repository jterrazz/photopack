# Test a change

Run the suite, put your test in the right place, and make the photos it needs without
adding an image to the repository.

## Run the tests

```bash
cargo test --workspace        # everything
cargo test -p photopack-core  # the core alone
```

On macOS, on 2026-09-02, that was 388 tests:

| Where                            | Tests | What they cover                        |
| -------------------------------- | ----- | -------------------------------------- |
| `crates/core/src/`               | 238   | One module each, beside its code       |
| `crates/core/tests/vault_e2e.rs` | 122   | Whole runs, through `Vault`            |
| `crates/cli/src/`                | 28    | The figures and order of the dashboard |

Linux runs fewer, because the HEIC tests need `sips` and are compiled only on macOS.

## Put your test in the right place

- **One function or one module?** In the `#[cfg(test)]` module at the end of the same file.
- **Scan, match, elect, pack or export together?** In `crates/core/tests/vault_e2e.rs`. It
  uses `Vault`, as the command does.

## Make the photos you need

No image is stored in the repository. A test draws its own with the `image` crate, in a
temporary folder.

**Make different photos differ in shape, not in color.** A gradient, a checkerboard,
stripes. The hash is taken in gray, so a red square and a blue one can look the same to
it, and your test would pass for the wrong reason.

**Need a RAW or a HEIC?** Use `create_file_with_jpeg_bytes()`. It writes JPEG data in a
file named `.cr2`, `.heic` or `.dng`. The scanner trusts the extension, so the file takes
the RAW or HEIC path with no encoder for either.

## What must never break

- **Different photos are never grouped.** This is the mistake that could cost someone a
  photo, so the end-to-end suite is built around it.
- **Each safeguard has its own test:** both hashes must agree, 2 bits at most after an EXIF
  match, and shots taken seconds apart stay apart.
- **The better format wins**, for every pair of ranks, and replaces the lesser one in the
  pack.
- **The two databases survive.** New, reopened, from before versions, from a later version:
  the catalog's tables, columns and indexes are pinned.
- **Without `sips`, export fails clearly.**

## Next

- [Matching rules](../reference/matching-rules.md) lists the thresholds a test can sit on.
- [Develop](develop.md#what-goes-with-a-change) says what else to send with the change.
