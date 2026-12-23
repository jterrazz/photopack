# Commands

Every `photopack` command, what it changes, and what it promises. `photopack --help`
prints the arguments.

## The commands

| Command                       | What it does                                                    |
| ----------------------------- | --------------------------------------------------------------- |
| `add <path>`                  | Registers a folder. Reads nothing yet                           |
| `rm <path>`                   | Forgets a folder and its photos. The files stay                 |
| `scan`                        | Indexes every registered folder and finds the copies            |
| `status`                      | Prints the dashboard                                            |
| `ls`                          | Lists every photo, with its group and role                      |
| `ls --dupes`                  | Lists the groups of copies                                      |
| `ls --dupes <id>`             | Shows one group, with the elected file marked `[SOURCE]`        |
| `pack [<path>]`               | Copies the best originals into the archive                      |
| `export <path> [--quality N]` | Converts them to HEIC, on macOS. `N` is 0 to 100, 85 by default |

To use another catalog than `~/.photopack/catalog.db`, put `--catalog <path>` before the
command: `photopack --catalog ~/work.db status`.

The folder given to `pack` or `export` must exist already.

## What they promise

- **`add` and `rm` touch no photo.** They edit the catalog. `rm` also drops the groups
  whose elected photo was in that folder, until the next scan.
- **`scan` reads only what changed.** It uses the modification time. It also forgets the
  files that disappeared, and rebuilds every group.
- **`pack` remembers its folder, `export` does not.**
  [Pack and export](../concepts/pack-and-export.md) says why, and what each removes or skips.

## The dashboard

`photopack status` prints an overview, then one row per folder.

| Overview     | Meaning                                       |
| ------------ | --------------------------------------------- |
| `Photos`     | Files indexed                                 |
| `Unique`     | Files left once the duplicates are taken away |
| `Groups`     | Photos that have several copies               |
| `Duplicates` | Copies that were not elected                  |
| `Disk Usage` | Size of all the files                         |
| `Savings`    | Size of the duplicates                        |
| `Sources`    | Folders registered                            |
| `Vault`      | Where the pack goes, or `not configured`      |

Each folder shows its photos, their size and its last scan.

## The list of files

`photopack ls` puts the groups first, each with its elected file on top. `Role` is one
of three:

| Role        | Meaning                     | Packed |
| ----------- | --------------------------- | ------ |
| `Best Copy` | Elected in its group        | Yes    |
| `Duplicate` | Another version was elected | No     |
| `Unique`    | Has no copy                 | Yes    |
