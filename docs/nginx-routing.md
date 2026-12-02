# nginx host routing

Source of truth: `nginx/conf/app.conf` (mounted read-only into the `nginx` container). Only port 80 is published. Each block proxies to `host.docker.internal:<port>`, which is the Docker bridge gateway, so the app must listen on `0.0.0.0`, not just `127.0.0.1`.

`*.test` names resolve to 127.0.0.1 through dnsmasq (set up by `bootstrap.sh`). Every other name (`*.local`, `lvh*`) needs a manual `/etc/hosts` entry; see [bootstrap.md](bootstrap.md).

| App | server_name | Host port |
|---|---|---|
| Partylite | partylite.local, lvh.at, lvh.de, lvh.ch, lvh.fr, lvh.pl, lvh.sk, lvh.cz, my.lvhpl.com, partylite.test, *.partylite.test | 3000 |
| Avon | lvhavon.com, *.lvhavon.com, avon.test, *.avon.test, avon.local | 3001 |
| Nature's Sunshine | lvhnsp.com, *.lvhnsp.com, nsp.test, *.nsp.test, nsp.local | 3002 |
| StampinUp | lvhstup.com, *.lvhstup.com, stampinup.test, *.stampinup.test, stup.local | 3003 |
| Monat | lvhmonat.com, *.lvhmonat.com, monat.test, *.monat.test, monat.local | 3004 |
| PartyOrder | lvhpoe.com, *.lvhpoe.com, partyorder.test, *.partyorder.test, pl.local | 3005 |
| Kwiverr | kwiverr.local, kwiverr.test, *.kwiverr.test | 3006 |
| ai_service | ai.local (passes WebSocket `Upgrade` headers) | 3050 |
| ProfVault | myprofvault.local, profvault.test, *.profvault.test, myprofvault.test, *.myprofvault.test | 1100 |
| OwnSites | ownsites.local | 1700 |
| Kibana | kibana.local, kibana.test | `kibana:5601` container, resolved per request |

The `listen 3000` / `server_name localhost` block at the top of the file is dead: port 3000 isn't published from the nginx container.

Kibana is the only container upstream. It uses `resolver 127.0.0.11` plus `set $kibana_upstream ...; proxy_pass $kibana_upstream;` so nginx still starts when kibana is stopped.

Logs go to `nginx/logs/<app>-access.log` / `<app>-error.log` on the host.
