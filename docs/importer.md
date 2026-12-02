# db-importer

`importer/import.sh` runs in the `db-importer` container (Ubuntu 22.04 with mysql/postgres/mongo clients, `inotify-tools`, `pigz`). It waits for mysql, postgres and mongo to be healthy, imports whatever is already in `input/{mysql,postgres,mongo}`, then watches those dirs (`close_write`, `create`, `move`) for new files. The container is `restart: "no"`: start it again with `docker compose up -d db-importer`.

## File names and target database

`db_from_name()` strips `.sql.gz`, `.archive.gz`, `.sql`, `.dump` and `.archive`, then keeps everything before the first `__`:

- `myapp__2026-12-01.sql.gz` -> database `myapp`
- `myapp.sql` (no `__`) -> database `myapp`: the whole base name
- `__x.sql` -> empty name -> imported as-is (MySQL: the dump must `CREATE DATABASE` / `USE` itself; Postgres: goes into `postgres`; Mongo: names inside the archive)
- Mongo directories use the directory name unchanged (no `__` stripping).

| Dir | Accepted | Action |
|---|---|---|
| `input/mysql` | `.sql`, `.sql.gz` | `CREATE DATABASE IF NOT EXISTS`, pipe into `mysql` |
| `input/postgres` | `.sql`, `.sql.gz`, `.dump` | create DB if missing; `.sql*` via `psql --single-transaction`, `.dump` via `pg_restore --clean --if-exists --jobs=4` |
| `input/mongo` | directory, `.archive`, `.archive.gz` | `mongorestore --drop` |

Anything else is logged as `skip` and left in place. Every processed file is deleted afterwards, **whether or not the import succeeded**. Postgres `.dump` and Mongo restores replace existing objects (`--clean` / `--drop`).

## Known bug: Postgres `.sql` imports

The importer prepends `SET wal_buffers='64MB'; SET max_wal_size='2GB';` to `.sql`/`.sql.gz` imports. Postgres rejects both at session level, which aborts the `--single-transaction` import: nothing is loaded, and the file is still deleted. Until `PG_SPEED_SETTINGS` drops those two settings, load Postgres SQL dumps by hand:

```bash
docker compose exec -T postgres psql -U root -d myapp < dump.sql
```

## Tuning

- MySQL session: `FOREIGN_KEY_CHECKS=0, UNIQUE_CHECKS=0, AUTOCOMMIT=0, SQL_LOG_BIN=0`, `--max-allowed-packet=512M`, `--net-buffer-length=16M`, with a trailing `COMMIT;`.
- Postgres session: `maintenance_work_mem=512MB`, `synchronous_commit=off` (plus the invalid settings above).
- Mongo: `--numParallelCollections=4 --numInsertionWorkersPerCollection=4`.
- `.gz` files are decompressed with `pigz -dc` if available, otherwise `gunzip -c`.

## MySQL `pyr` user

On startup the importer runs `GRANT ALL PRIVILEGES ON *.* ... WITH GRANT OPTION` for `pyr@%`, `pyr@localhost` and `pyr@127.0.0.1`. It does not create the user; if `pyr` doesn't exist, the grant is skipped with a log line. The user already exists in the current `data/mysql`; no init script for it is checked in.

## Double execution on first boot

`input/{mysql,postgres,mongo}` are also mounted read-only as each DB's `/docker-entrypoint-initdb.d`. When the DB starts with an empty `data/` dir, the image's own init runs those files, and then the importer processes (and deletes) them too.
