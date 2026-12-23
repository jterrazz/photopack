# One copy to keep, one to make again

`pack` builds an archive you keep. `export` makes a small library you can throw away and
make again. Both start from the same photos: the best of each group, and every photo that
has no copy.

## The same photo, written twice

`photopack pack ~/PhotoArchive` copies the elected `birthday.jpg` byte for byte. Its
SHA-256 becomes its name:

```text
PhotoArchive/
  9f/
    9f3c…e1.jpg
  .photopack/
    manifest.sqlite
```

`photopack export ~/SmallPhotos` converts the same photo to HEIC, under the day it was
taken:

```text
SmallPhotos/
  2024/06/15/
    birthday.heic
```

The first is safe and hard to browse. The second is easy to browse and compressed. That
is why they are [two commands](../decisions/003-pack-export-split-content-addressable.md).

## Pack: the content is the name

- **No name can clash.** Two photos named `IMG_0001.jpg` have different contents, so they
  get different names. The full path is `{hash[..2]}/{hash}.{ext}`.
- **The original name is not lost.** `.photopack/manifest.sqlite` records it, with the
  format, the size, the date and the camera.
- **The address is remembered.** After the first run, `photopack pack` alone writes to
  the same place.
- **The archive is also a source.** Its folder is registered for scanning, so its photos
  stay known if you later delete the folders they came from.
- **It follows your library.** When a better version of a photo appears, pack writes it
  and removes the one it replaces.

> [!WARNING]
> Pack removes from the archive what the catalog does not know. After `photopack rm`, run
> `photopack scan` before the next `photopack pack`. With a new catalog, add
> the archive with `photopack add`, then scan.

## Export: small, dated, disposable

- **The date** is the EXIF date, or the modification time when there is none.
- **A photo already there is skipped**, so a second export only adds what is new. To
  apply another quality, export to an empty folder.
- **The address is never remembered.** You give it each time, because an export can go
  anywhere.
- **It needs no pack.** It reads from the folders you added.

Two different photos with the same name and the same day get the same path, so only one
of them is kept. If you use two cameras that number their files alike, compare the counts.

A photo that cannot be copied or converted is left out of the counts, with no message.
When copied or converted, plus skipped, is less than the total, that is why.

## Why HEIC, and why `sips`

HEIC uses HEVC compression, and keeps more detail than JPEG at the same size. macOS ships
a converter, `sips`, which photopack calls once per photo. That adds no dependency, and
`sips` reads what macOS can read, RAW included.

The price is the platform: `sips` exists only on a Mac. Elsewhere, `export` stops with
`sips command not available: this feature requires macOS`.

## Choosing a quality

`--quality` goes from 0 to 100, and starts at 85. The figures are estimates to help you
choose. This repository does not measure them.

| Quality | Size against JPEG | What you may see            | Good for        |
| ------- | ----------------- | --------------------------- | --------------- |
| 95      | About 40% smaller | Nothing                     | Archiving       |
| 85      | About 60% smaller | Almost nothing              | Most libraries  |
| 75      | About 70% smaller | Very little                 | Saving the most |
| 50      | About 80% smaller | Loss, when you look closely | Not recommended |

## Next

- [Commands](../reference/cli.md) has the arguments of both.
- [ADR-003](../decisions/003-pack-export-split-content-addressable.md) tells what the
  split replaced, and what it costs.
