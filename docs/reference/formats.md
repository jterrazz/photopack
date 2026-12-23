# Formats

What photopack reads, how it compares each format, and what it writes. A file is
recognized by its extension.

## What it reads

| Format | Extensions                                                     | Compared by         |
| ------ | -------------------------------------------------------------- | ------------------- |
| RAW    | `.cr2`, `.cr3`, `.nef`, `.arw`, `.orf`, `.raf`, `.rw2`, `.dng` | SHA-256, EXIF       |
| TIFF   | `.tif`, `.tiff`                                                | SHA-256, EXIF, look |
| PNG    | `.png`                                                         | SHA-256, EXIF, look |
| JPEG   | `.jpg`, `.jpeg`                                                | SHA-256, EXIF, look |
| HEIC   | `.heic`, `.heif`                                               | SHA-256, EXIF       |
| WebP   | `.webp`                                                        | SHA-256, EXIF, look |

"Look" is the [perceptual hash](matching-rules.md#from-image-to-hash). RAW and HEIC have
none, because the `image` crate cannot decode them here.
`PhotoFormat::supports_perceptual_hash()` holds that list.

When copies compete, [the order of the formats](../concepts/source-of-truth.md) decides.

## What it writes

| Command            | Output                           | Layout                     |
| ------------------ | -------------------------------- | -------------------------- |
| `photopack pack`   | The original file, byte for byte | `{hash[..2]}/{hash}.{ext}` |
| `photopack export` | HEIC, made by `sips` on macOS    | `YYYY/MM/DD/<name>.heic`   |

## Where photos can come from

Folders your computer can open. There is no connection to an online photo service.
