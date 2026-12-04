# Basic Services

One Docker Compose project with the local services every other project shares:

| Service | What it's for | Where |
| --- | --- | --- |
| MySQL 8.4 | One database server for every project, each with its own database. Same version as production. | `localhost:3307` (host), `db:3306` (other containers) |
| Adminer | A web UI for the database. | http://localhost:8080 |
| Mailpit | Catches every email local projects send, so nothing reaches a real inbox. | http://localhost:8025 (UI), SMTP on `mailpit:1025` |
| nginx proxy | The front door for every project's `.test` address, with HTTPS. | ports 80 and 443 |
| Redis Commander | A web UI for looking inside Redis. Off by default: `make start-redis` / `make stop-redis`. | http://localhost:8081 |

Redis itself isn't here: projects that need it run their own. Redis Commander
reaches them through `REDIS_HOSTS` in `.env` (`label:host:port`, comma-separated,
e.g. `reuselists:reuselists-redis:6379` for a container on the `shared`
network). Without it, it looks for a Redis published on the Mac's port 6379.

## Setup

Copy `.env.example` to `.env` and set `DB_NAME` (the default database for
import and dump) and `DB_PASSWORD` (MySQL's root password). Then:

```shell
make start
```

`make` on its own lists every command.

## Joining a project to these services

Other projects join the `shared` network, then reach the services by name
(`db`, `mailpit`), and the proxy reaches them:

```yml
services:
  some-service:
    networks:
      - shared

networks:
  shared:
    external: true
```

## Adding a project's .test address

1. Add the name to the `127.0.0.1` line in `/etc/hosts`, e.g. `myapp.test`.
2. Make a certificate with [mkcert](https://github.com/FiloSottile/mkcert)
   (`brew install mkcert`, then `mkcert -install` once), from the `certs` folder:
   `mkcert myapp.test`.
3. Add a server block for it in `nginx/default.conf`, copying an existing one,
   with the project's container name and port as the upstream.
4. `docker compose restart proxy`.

## Database import and export

```shell
make db-import FILE=sql-file.sql [DB_NAME=db_name]
make db-dump [DB_NAME=db_name]
```

Both default to `DB_NAME` from `.env`. Dumps go in `./dumps`.
