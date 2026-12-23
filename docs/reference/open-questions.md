# Open questions

What photopack does not do yet, and what is still undecided. If one of these brought you
here, it is a good place to start a conversation.

## Not built yet

| Idea                                           | State                                      |
| ---------------------------------------------- | ------------------------------------------ |
| `verify` and `prune` commands                  | Designed                                   |
| `photopack-ffi`, the C library for the Mac app | Expected by the app, not in this workspace |
| Google Photos, NAS and SMB as sources          | Designed                                   |
| PhotoKit, Windows and Lightroom readers        | Designed                                   |
| A WebAssembly build of the core                | Designed. `turbojpeg` is optional for it   |
| Albums and tags                                | Scope not decided                          |

## Not decided yet

- **Should RAW files be decoded to compare their look?** Matching would be more accurate,
  and much slower.
- **From which confidence should a group be accepted without review?** Every group counts
  today.
- **Should photopack ever delete a source file?** It only reads them today.
- **Which layout should the outputs have?** The source's folders, one flat folder, or dates.
- **What can read the quality of a JPEG?** `kamadak-exif` does not give it.
- **How much of the core can run in WebAssembly?** File access and SQLite stand in the way.
- **How many photos should a quality preview show?** A random sample, or the worst results.
