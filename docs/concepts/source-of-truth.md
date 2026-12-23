# The best copy wins, and the rule is short

Each group of copies elects one file to stand for the photo. The code calls it the
source of truth. It is the one `pack` keeps and `export` converts.

## One election

You have three files of the same shot: a 25 MB CR2 from the camera, an 8 MB JPEG, and
a 3 MB HEIC.

The CR2 wins. A RAW file holds what the sensor saw, and the two others were made from
it. The JPEG and the HEIC stay in your folders, and out of the archive.

## Format first, then size, then age

```text
a group of copies
        │
        ▼
the best format
        │ several?
        ▼
the largest file
        │ still several?
        ▼
the oldest file
        │
        ▼
source of truth
```

1. **Format**, because it says how much was thrown away.

    | Rank | Format | Extensions                                                     |
    | ---- | ------ | -------------------------------------------------------------- |
    | 1    | RAW    | `.cr2`, `.cr3`, `.nef`, `.arw`, `.orf`, `.raf`, `.rw2`, `.dng` |
    | 2    | TIFF   | `.tiff`, `.tif`                                                |
    | 3    | PNG    | `.png`                                                         |
    | 4    | JPEG   | `.jpg`, `.jpeg`                                                |
    | 5    | HEIC   | `.heic`, `.heif`                                               |
    | 6    | WebP   | `.webp`                                                        |

2. **Size**, because the larger of two files in one format was usually compressed less.
3. **Age**, by modification time, because a re-export comes after its original. This is
   a weak sign, so it is asked last.

## More elections

| Copies                | Elected        | Why                                |
| --------------------- | -------------- | ---------------------------------- |
| JPEG 12 MB, JPEG 4 MB | The 12 MB JPEG | Same format, larger file           |
| HEIC 5 MB, JPEG 8 MB  | The JPEG       | JPEG ranks above HEIC              |
| TIFF 45 MB, DNG 30 MB | The DNG        | RAW ranks above TIFF, even smaller |
| CR2 25 MB, DNG 30 MB  | The DNG        | Both are RAW, the DNG is larger    |

## Where it stops

The rule reads the format, the size and the date of a file. It does not look at the
picture, so an edited JPEG loses to the RAW it came from.

## Next

- [Pack and export](pack-and-export.md) shows what happens to the winner.
- [Deduplication](deduplication.md) explains how the group was formed.
