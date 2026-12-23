# Matching rules

The exact rules behind [deduplication](../concepts/deduplication.md), as the code in
`crates/core/src/matching/` and `crates/core/src/hasher/` applies them.

## Signals

| Signal          | What is compared                                                          |
| --------------- | ------------------------------------------------------------------------- |
| SHA-256         | The whole file, read through a 64 KB buffer                               |
| EXIF            | `DateTimeOriginal`, or `DateTime` when it is absent, and the camera model |
| Perceptual hash | aHash and dHash, 64 bits each, by Hamming distance                        |

- A file with an EXIF date and no camera model is compared under the model `unknown`.
- Hamming distance is the number of bits that differ. Lower is closer.
- aHash is stored in the catalog column named `phash`, dHash in `dhash`.

## Thresholds

| Constant                       | Bits |
| ------------------------------ | ---- |
| `PHASH_NEAR_CERTAIN_THRESHOLD` | 2    |
| `PHASH_HIGH_THRESHOLD`         | 2    |
| `PHASH_PROBABLE_THRESHOLD`     | 3    |

Copies across formats land at a distance of 0 to 2, and distinct photos at 3 or more.
When either photo has no dHash, aHash alone must be within the High threshold.

## Confidence levels

| Level        | Meaning                                                    |
| ------------ | ---------------------------------------------------------- |
| Certain      | Identical SHA-256                                          |
| Near-certain | EXIF match alone, or a perceptual distance of 2 or less    |
| High         | EXIF match confirmed by a perceptual distance of 2 or less |
| Probable     | Perceptual match at a distance of 3                        |
| Low          | Defined, and given to nothing today                        |

## The five phases

| Phase | Groups                                                                      |
| ----- | --------------------------------------------------------------------------- |
| 1     | Files with the same SHA-256                                                 |
| 2     | Files with the same EXIF date and camera model, grouped or not              |
| 3     | A photo still alone, against every photo, by perceptual hash in a BK-tree   |
| 4     | Overlapping groups, merged into one at the lowest confidence                |
| 5     | A photo with no perceptual hash still alone, into a group with its EXIF key |

Phase 2 removes a member that has a hash and is more than 2 bits away, in either hash, from
every other hashed member. A member with no hash stays, and so does the only one that has a hash.

Phase 3 rejects a pair from the same camera model whose dates differ by 60 seconds or
less, unless the dates are identical.

Phase 4 asks for one pair of aHashes within 3 bits, one from each side, among the
members the groups do not share. It merges without that proof when one group contains
the other, or when one side has no hash.

## From image to hash

| Step       | JPEG                                     | PNG, TIFF, WebP                      |
| ---------- | ---------------------------------------- | ------------------------------------ |
| Decode     | `turbojpeg`, full size, straight to gray | `image`, full size, to RGB           |
| Turn       | EXIF orientation applied                 | EXIF orientation applied             |
| Shrink     | `fast_image_resize`, 9×8                 | `fast_image_resize`, 9×8             |
| Go to gray | Already done                             | BT.601, on the 72 pixels that remain |

- **Orientation comes first** because an iPhone stores the pixels lying down with a
  rotation tag, while an export turns them. Without the step, one photo hashes about 33
  bits away from itself.
- **Decoding stays full size.** [ADR-002](../decisions/002-full-resolution-decode-no-dct-scaling.md)
  has the reason.
- **A JPEG that `turbojpeg` cannot read** goes through the `image` crate.
- **`--no-default-features`** builds without `turbojpeg`, for a pure Rust decoder.

## The order of work in a scan

1. SHA-256 and EXIF for each new or changed file, in parallel.
2. The results are grouped by SHA-256. A hash already in the catalog is reused.
3. Perceptual hashes for one file of each remaining set, in parallel.

Four copies of a photo cost one decode. A new copy of a known photo costs none.
