# Three clues that two files are one photo

photopack compares files in three ways, because each way is blind to something another
one sees. Knowing the three explains why two photos were grouped, or were not.

## One birthday, four files

| File                   | What it is                                                   |
| ---------------------- | ------------------------------------------------------------ |
| `iCloud/IMG_4021.HEIC` | The original, from the phone                                 |
| `usb/IMG_4021.HEIC`    | A plain copy of it                                           |
| `Photos/birthday.jpg`  | A JPEG export, with its date kept                            |
| `Photos/from-chat.jpg` | The JPEG after a chat app compressed it and removed its date |

- **The bytes** (SHA-256) join the two HEIC files. They are identical, so there is no
  doubt.
- **The moment** (EXIF) joins the HEIC and `birthday.jpg`: same date and time, same
  camera model.
- **The look** (a perceptual hash) joins the two JPEG files. The date is gone, but the
  picture is the same.

The groups overlap, so they become one group of four.

## What each clue misses

| Clue            | Says yes when                      | Is blind to                               |
| --------------- | ---------------------------------- | ----------------------------------------- |
| SHA-256         | The files are identical            | The same photo in another format          |
| EXIF            | Date and camera model are the same | Files whose EXIF is missing or unreadable |
| Perceptual hash | The images look the same           | HEIC and RAW, which are not decoded here  |

## A look, reduced to 64 bits

Each image is shrunk to 9 by 8 gray pixels, and two hashes are taken from it. The first
(aHash) compares each pixel with the average brightness. The second (dHash) compares
each pixel with its neighbor.

Two photos look the same when few bits differ in **both** hashes. The two react to
different things, so asking for both removes most false matches. The limits are tight on
purpose, 3 bits out of 64 at most: a missed copy costs you some space, a wrong match
could cost you a photo.

## A burst is not a duplicate

Three shots of the candles, two seconds apart, are nearly the same image. They are three
photos. When two photos come from the same camera model and were taken up to 60 seconds
apart, but not at the same instant, looking alike is not enough. A true copy keeps the
exact time.

## Five passes, from certain to likely

1. **Same bytes** make a group.
2. **Same moment** makes a group, after the images that can be compared are compared.
3. **Same look** is tried for each photo that is still alone.
4. **Groups that overlap** are merged, unless their other members look different. Without
   that check, one ambiguous photo would chain unrelated groups together.
5. **A lone HEIC or RAW** joins a group that shares its date and camera.

The fifth pass closes a hole. In pass 2, two JPEG versions can fail the strict
comparison and leave their HEIC alone. Pass 3 may still group the JPEG files, but it
cannot see a HEIC. Pass 5 puts it back.

Each group carries a confidence level. A merged group keeps the lowest of its parts,
since a chain is as sure as its weakest link.

## Phash version tracking

`PHASH_VERSION`, in `crates/core/src/lib.rs`, names the current way of computing the
hashes. Hashes computed in two different ways cannot be compared. So when the version
changes, the next scan clears every stored hash and computes it again.

It also resets every stored modification time. Without that, the scan would see
unchanged files, skip them, and leave them with no hash for good.

## Where it stops

photopack never looks inside a RAW or HEIC file. If its EXIF date is missing or cannot
be read, only an identical copy will be matched.

## Next

- [Source of truth](source-of-truth.md) picks the winner of the group you just built.
- [Matching rules](../reference/matching-rules.md) gives every threshold and exception.
- [ADR-002](../decisions/002-full-resolution-decode-no-dct-scaling.md) tells of a
  speedup that was tried three times, and broke matching each time.
