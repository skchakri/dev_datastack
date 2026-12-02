# CLAUDE.md

Shared local Docker data stack for every project on this machine: MySQL 8.0, PostgreSQL 17 (pgvector), MongoDB 7, Redis 7, Elasticsearch 6.8.23 + 8.14.3, Kibana 8.14.3, a `db-importer` that auto-loads dumps, and an nginx that routes `*.local` / `*.test` / `lvh*` hostnames to apps on host ports. There is no application code: the repo is `docker-compose.yml`, `nginx/conf/app.conf`, `importer/import.sh` and `bootstrap.sh`. User-facing overview: [README.md](README.md).

Other projects get connection details from the global `dev-datastack` skill (`~/.claude/skills/dev-datastack/SKILL.md`). If you change ports, credentials, services or routing here, say so: that skill and the global CLAUDE.md copy these facts.

## Commands

```bash
docker compose config -q              # validate compose (no tests or linters in this repo)
docker compose ps                     # status (kibana and db-importer are often stopped; that's normal)
docker compose logs -f <service>      # e.g. db-importer, nginx
docker compose up -d <service>        # start one service; ask before up/down/restart, other projects depend on this stack
docker compose exec nginx nginx -t    # check nginx config, then: docker compose exec nginx nginx -s reload
docker compose exec postgres psql -U root
docker compose exec mysql mysql -uroot -p"$MYSQL_ROOT_PASSWORD"
docker compose exec mongo mongosh -u root -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin
docker compose exec redis redis-cli
./bootstrap.sh                        # one-time host setup; interactive, uses sudo (see docs/bootstrap.md)
```

Credentials come from `.env` (gitignored, written by `bootstrap.sh`; the user is `root` for all three DBs). `.env.example` is out of date (see Gotchas).

## Layout

- `docker-compose.yml`: 9 services on the `devnet` bridge: mysql, postgres, mongo, redis, elasticsearch (ES 6, ports 9200/9300), elasticsearch-8 (9201/9301), kibana (5601, talks to ES 8 via `kibana/config/kibana.yml`), db-importer, nginx (only port 80 published). Data is bind-mounted under `data/` (root-owned, gitignored).
- `nginx/conf/app.conf`: one `server` block per app, `proxy_pass http://host.docker.internal:<port>`. Hostname to port table: [docs/nginx-routing.md](docs/nginx-routing.md).
- `importer/`: `Dockerfile` + `import.sh` (inotifywait watcher on `input/{mysql,postgres,mongo}`). Naming rules and tuning: [docs/importer.md](docs/importer.md).
- `bootstrap.sh`: installs Docker/dnsmasq/VLC, writes `.env`, sysctl, `/etc/hosts`, the dnsmasq `.test` TLD, then starts the stack. Details: [docs/bootstrap.md](docs/bootstrap.md).

## Conventions

- pgAdmin and Adminer were removed on 2026-11-23 to save memory. There is no web DB UI; don't re-add one without asking.
- Every service except db-importer is `restart: unless-stopped`. db-importer is `restart: "no"` on purpose: after a reboot or crash, start it with `docker compose up -d db-importer`.
- New app hostname: add a `server` block to `nginx/conf/app.conf` (copy an existing one), prefer a `<app>.test` name (dnsmasq resolves `*.test` to 127.0.0.1 with no `/etc/hosts` edit), and add a row to `docs/nginx-routing.md`.
- MySQL/Postgres flags trade durability for speed (`innodb-flush-log-at-trx-commit=2`, `synchronous_commit=off`, `max_connections=500`). Dev only; never copy them to production.

## Gotchas

- nginx sets `resolver 127.0.0.11` and puts the kibana upstream in a variable, so kibana is resolved per request and nginx starts even when kibana is stopped. A container upstream added later needs the same `set $var ...; proxy_pass $var;` pattern, or nginx crash-loops on "host not found in upstream". Host apps (`host.docker.internal`) don't need it.
- nginx reaches host apps through the Docker bridge gateway, so an app bound only to `127.0.0.1` returns 502. Bind it to `0.0.0.0` (e.g. `rails s -b 0.0.0.0`).
- There is no `listen 443` block. The TLS cert that bootstrap generates in `nginx/certs/` is mounted but unused, and the `listen 3000` block can't be reached because port 3000 isn't published.
- The importer **deletes every file it processes, even when the import fails** (`psql` exits 0 on SQL errors). Keep your own copy of any dump you drop into `input/`.
- Postgres `.sql`/`.sql.gz` imports are currently broken. `import.sh` prepends `SET wal_buffers` / `SET max_wal_size`, which Postgres rejects at session level, so the `--single-transaction` import aborts and rolls back. `.dump` files (`pg_restore`) still work. Verified 2026-12-02.
- `input/mysql`, `input/postgres` and `input/mongo` are also mounted as each DB's `/docker-entrypoint-initdb.d`. On a first boot with an empty `data/` dir, files there run twice: once through the image's init and once through the importer.
- `input/nginx/app.conf` is bootstrap's fallback copy of the nginx config and is stale: it still has the pgAdmin vhost and the old StampinUp/NSP ports. `nginx/conf/app.conf` is the live file.
- `.env.example` is stale: it still has the `PGADMIN_*` variables and `POSTGRES_USER=postgres`, while bootstrap and the live `.env` use `root`.
