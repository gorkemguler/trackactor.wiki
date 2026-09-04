# Deployment

## Docker Compose

```bash
docker compose up -d --build
```

| Service | Port | Notes |
| --- | --- | --- |
| `web` | `8080:80` | nginx — serves the built frontend, proxies `/api` to `backend` |
| `backend` | `expose 8000` | FastAPI; SQLite DB + evidence files in the `trackactor-data` volume |
| `db` | — | Postgres, only with `--profile postgres` |

Both `web` and `backend` have healthchecks; `web` waits for `backend` to be
healthy before it starts.

Set configuration by adding `environment:` entries to the `backend` service, or
an `env_file`. See [[Configuration]].

## Postgres

```bash
docker compose --profile postgres up -d --build
```

Then point the backend at it — in `docker-compose.yml` under `backend.environment`:

```yaml
TRACKACTOR_DB_URL: postgresql+psycopg://trackactor:trackactor@db:5432/trackactor
```

Migrations run automatically on startup. The Postgres data lives in the
`trackactor-pg` volume. The test suite runs against SQLite **and** Postgres in
CI, so both are supported paths.

## Behind a reverse proxy

trackactor speaks plain HTTP. Terminate TLS at your proxy (nginx / Caddy /
Traefik) and forward to the `web` container. The app sets a `SameSite=Lax`,
`HttpOnly` session cookie; if you serve it over HTTPS, make sure your proxy
doesn't strip `Set-Cookie`.

## Hardening checklist

Before you expose an instance beyond a trusted LAN:

- [ ] `TRACKACTOR_REQUIRE_LOGIN=true` (and/or `TRACKACTOR_REQUIRE_KEY=true`)
- [ ] `TRACKACTOR_ADMIN_TOKEN=<long random string>`
- [ ] Create real users; `python -m app.users passwd analyst` or delete the demo user
- [ ] `TRACKACTOR_CORS_ORIGINS` set to your real frontend origin
- [ ] TLS at the proxy
- [ ] The `trackactor-data` volume is backed up (it holds the DB **and**
      evidence files)
- [ ] Decide who gets `write` API keys vs `read`

## Upgrading

`git pull && docker compose up -d --build`. `init_db()` runs
`alembic upgrade head` on startup and adopts a pre-migration database
automatically, so there's no manual migration step. Back up the volume first
anyway.

## Backups

Everything durable is in the `trackactor-data` volume (`/data` in the container):
`trackactor.db` and `attachments/`. For Postgres, back up the `trackactor-pg`
volume or `pg_dump` the database, plus the `attachments/` directory from
`trackactor-data`.
