# One file remembers your library

The catalog is a SQLite file at `~/.photopack/catalog.db`. It holds every photo indexed,
every group found and the few settings to remember. Delete it and you lose no
photo, only your list of folders and the work of the last scan.

## What a second scan already knows

You scanned 10,000 photos yesterday, and added 12 today. The scan compares each file's
modification time with the catalog, reads the 12 new ones, and leaves the rest alone.
Photos you deleted leave the catalog too. Then the groups are rebuilt from scratch, since
one new photo can change them.

One catalog is one library. All your folders share it, which is how a photo on a USB drive
is matched with one in iCloud. For a second library, name another file:

```bash
photopack --catalog ~/work.db status
```

## Why SQLite

One file is copied to be saved, and opened by any SQLite tool to be inspected. There is no
server to run, and SQLite is built into the program. It runs in WAL mode, so the catalog
can be read while a scan writes.

## Tables

| Table              | One row for each                                                           |
| ------------------ | -------------------------------------------------------------------------- |
| `photos`           | File: path, size, mtime, format, sha256, phash, dhash, EXIF fields, source |
| `sources`          | Folder you added, and when it was last scanned                             |
| `duplicate_groups` | Group, with its elected photo and its confidence                           |
| `group_members`    | Photo in a group                                                           |
| `config`           | Setting: `vault_path`, `phash_version`, `schema_version`                   |

The pack's address is `vault_path`. The export's is not there, because
[an export goes wherever you say each time](pack-and-export.md).

## Indexes

| Index                     | Makes this quick                          |
| ------------------------- | ----------------------------------------- |
| `idx_photos_sha256`       | Finding identical files                   |
| `idx_photos_source`       | Listing one folder's photos               |
| `idx_photos_path`         | Finding a file by its path                |
| `idx_photos_source_mtime` | Checking what changed since the last scan |
| `idx_group_members_photo` | Going from a photo to its group           |

## Many rows, one transaction

`upsert_photos_batch()` writes all the photos of a folder at once, and
`replace_groups_batch()` replaces all the groups. Reading follows the same idea:
`list_groups()` is one joined query, and `stats_summary()` returns three counts from one.

## Schema versioning

`schema_version` is 1 today. When the catalog opens, `schema::migrate()` runs the
migrations it lacks, in one transaction.

- **A catalog from before versions existed** becomes version 1.
- **A catalog from a newer photopack** is refused with `SchemaTooNew`, because reading it
  wrongly would be worse than not reading it.

To change the schema, raise `SCHEMA_VERSION`, write `migrate_vN_to_vM()`, and append it to
the `MIGRATIONS` array. No migration has been written yet, so test the first one on a real
version 1 catalog.

## Next

- [Develop](../guides/develop.md) says what else goes with a schema change.
- [Architecture](architecture.md) shows who writes to the catalog, and when.
