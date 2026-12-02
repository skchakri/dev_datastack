# Dev Data Stack

A Docker-based local data stack: **MySQL 8.0**, **PostgreSQL 17** (pgvector), **MongoDB 7**, **Redis 7**, **Elasticsearch 6.8.23 and 8.14.3**, **Kibana 8.14.3**, an automatic dump importer, and an **nginx** reverse proxy that routes local hostnames to apps running on the host.

## Quick start

Requires Ubuntu/Debian (or WSL2).

```bash
git clone https://github.com/skchakri/dev_datastack.git
cd dev_datastack
./bootstrap.sh
```

`bootstrap.sh` installs Docker (if missing) and dnsmasq, prompts for DB credentials (defaults `root` / `password`) and writes `.env`, sets `vm.max_map_count` for Elasticsearch, makes `*.test` resolve to 127.0.0.1, and starts the stack. It uses `sudo` and changes host files; see [docs/bootstrap.md](docs/bootstrap.md).

## Services

| Service | Host port(s) | Notes |
|---|---|---|
| MySQL 8.0 | 3306 | user from `.env` (default `root`) |
| PostgreSQL 17 + pgvector | 5432 | user from `.env` (default `root`) |
| MongoDB 7 | 27017 | `authSource=admin` |
| Redis 7 | 6379 | AOF persistence on |
| Elasticsearch 6.8.23 | 9200, 9300 | security disabled |
| Elasticsearch 8.14.3 | 9201, 9301 | security disabled |
| Kibana 8.14.3 | 5601 | also http://kibana.local / http://kibana.test; uses ES 8 |
| nginx | 80 | routes hostnames to host ports, see [docs/nginx-routing.md](docs/nginx-routing.md) |
| db-importer | none | loads dumps from `input/`, see below |

There is no web database UI (pgAdmin and Adminer were removed). Use the shells below.

## Importing dumps

Drop a file into `input/mysql`, `input/postgres` or `input/mongo`. The database name is everything before `__` in the file name:

```bash
cp myapp__2026-12-01.sql.gz input/mysql/       # -> MySQL database `myapp`
cp myapp__backup.dump      input/postgres/     # -> Postgres database `myapp` (pg_restore)
cp myapp__prod.archive.gz  input/mongo/        # -> Mongo database `myapp`
```

Accepted: MySQL `.sql`/`.sql.gz`; Postgres `.sql`/`.sql.gz`/`.dump`; Mongo dump directories, `.archive`/`.archive.gz`. **Files are deleted after processing, even if the import failed.** Keep a copy. Postgres `.sql` imports are currently broken; use `.dump` files or `psql` by hand. Full rules: [docs/importer.md](docs/importer.md).

The importer doesn't restart on its own. If it isn't running:

```bash
docker compose up -d db-importer
docker compose logs -f db-importer
```

## Common commands

```bash
docker compose up -d                 # start everything
docker compose down                  # stop everything
docker compose ps                    # status
docker compose logs -f <service>     # logs

docker compose exec mysql mysql -uroot -p
docker compose exec postgres psql -U root
docker compose exec mongo mongosh -u root -p --authenticationDatabase admin
docker compose exec redis redis-cli
```

Backups (load `.env` first so the password variables are set):

```bash
set -a; . ./.env; set +a
docker compose exec -T mysql mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" mydb > mydb.sql
docker compose exec -T postgres pg_dump -U root mydb > mydb.sql
docker compose exec -T mongo mongodump -u root -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --db mydb --archive > mydb.archive
```

## Project structure

```
dev_datastack/
├── bootstrap.sh          # interactive host setup
├── docker-compose.yml    # service definitions
├── .env                  # credentials (gitignored, written by bootstrap.sh)
├── input/                # drop dumps here (mysql/, postgres/, mongo/)
├── data/                 # persistent DB storage (gitignored)
├── importer/             # db-importer image + import.sh
├── nginx/conf/app.conf   # hostname -> host port routing
├── kibana/config/        # kibana.yml (points at elasticsearch-8)
└── docs/                 # routing, importer and bootstrap details
```

## Troubleshooting

- **Elasticsearch won't start:** `sudo sysctl -w vm.max_map_count=262144` (bootstrap also persists it).
- **502 from an nginx hostname:** the app isn't running on its host port, or it's bound to `127.0.0.1` only. Bind it to `0.0.0.0`.
- **`.local` / `lvh*` name doesn't resolve:** add it to `/etc/hosts`, or use the `<app>.test` name.
- **Port conflict:** `sudo ss -ltnp | grep :3306`.
- **nginx logs:** `tail -f nginx/logs/*-error.log`.

## System requirements

At least 4 GB RAM (each Elasticsearch has a 1 GB heap). Host ports used: 80, 3306, 5432, 5601, 6379, 9200, 9201, 9300, 9301, 27017.
