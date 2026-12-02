# bootstrap.sh: host changes

`./bootstrap.sh` is interactive and uses `sudo`. Steps, in order:

1. Installs Docker Engine + Compose plugin if `docker` is missing, and adds `$USER` to the `docker` group. Also installs VLC (unrelated to the stack) and `dnsmasq`.
2. Prompts for DB credentials (default `root` / `password` for MySQL, Postgres and Mongo) and **overwrites** `.env` with them.
3. Optionally copies dump files you name into `input/*`.
4. Copies `input/nginx/app.conf` to `nginx/conf/app.conf` if the latter is missing. The fallback copy is stale; the live config is `nginx/conf/app.conf`.
5. Appends one line to `/etc/hosts`, only if `kibana.local` isn't there yet: `127.0.0.1 kibana.local postgres.local partylite.local my.lvhpartylite.com lvhavon.com lvhstup.com lvhnsp.com lvhmonat.com partyorder.lvhpartylite.com`. That list is partial and partly stale: `postgres.local` and the two `*.lvhpartylite.com` names have no nginx vhost, and most current names (`lvhpoe.com`, `*.local` shortcuts, `myprofvault.local`, `ownsites.local`, `ai.local`, wildcard subdomains) are missing. Add those by hand, or use the `.test` names.
6. Generates a self-signed cert at `nginx/certs/localhost.{crt,key}` if missing. No nginx server block uses it.
7. Sets `vm.max_map_count=262144` (needed by Elasticsearch) with `sysctl -w` and appends it to `/etc/sysctl.conf`.
8. Writes `/etc/dnsmasq.d/test-tld.conf` (`address=/test/127.0.0.1`) and `/etc/systemd/resolved.conf.d/test-tld.conf` (`Domains=~test`), restarts systemd-resolved, enables dnsmasq, and checks with `resolvectl query foo.test`.
9. Runs `docker compose --env-file .env up -d`.

The URL list it prints at the end includes `ownsites.test` and `*.lvhpartylite.com` names that nginx doesn't serve; see [nginx-routing.md](nginx-routing.md) for the real list.
