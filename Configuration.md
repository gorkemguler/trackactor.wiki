# Configuration

Everything is set with environment variables (prefix `TRACKACTOR_`), or a
`backend/.env` file. See `backend/.env.example` for the full list with defaults.

## Settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `TRACKACTOR_DB_URL` | `sqlite:///./trackactor.db` | SQLAlchemy URL. Postgres: `postgresql+psycopg://user:pass@host:5432/trackactor` |
| `TRACKACTOR_CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | origins allowed to call the API in local dev (browser-extension origins are always allowed) |
| `TRACKACTOR_REQUIRE_KEY` | `false` | when `true`, every `/api` call needs an `X-API-Key`; writes need a `write`-scoped key |
| `TRACKACTOR_REQUIRE_LOGIN` | `false` | when `true`, the web UI shows a login screen and `/api` needs a session cookie (an API key still works for automation) |
| `TRACKACTOR_SESSION_TTL_HOURS` | `12` | session lifetime |
| `TRACKACTOR_ADMIN_TOKEN` | *(empty)* | guards `/api/keys`, `/api/webhooks` and user creation — see below |
| `TRACKACTOR_DATA_DIR` | `./data` | where evidence files are written |
| `TRACKACTOR_MAX_UPLOAD_MB` | `25` | attachment size cap |
| `TRACKACTOR_DB_POOL_SIZE` | `5` | connection pool size (non-sqlite) |
| `TRACKACTOR_DB_MAX_OVERFLOW` | `10` | pool overflow (non-sqlite) |

## Security postures

trackactor ships open so a clone runs with zero setup. Two independent switches
lock it down; they compose.

### Open (default)

No auth anywhere. Run it on an internal network or behind your own proxy. The
`/api/keys` / `/api/webhooks` / user-creation routes are also open.

### API-key only — `TRACKACTOR_REQUIRE_KEY=true`

Every `/api` request needs `X-API-Key`. `GET`/`HEAD` accept any key; `POST` /
`PATCH` / `DELETE` need a key whose `scope` is `write`. `/api/health`,
`/api/meta/*` and `/api/docs` stay open. Set `TRACKACTOR_ADMIN_TOKEN` too, or
you can't create keys.

### Session login — `TRACKACTOR_REQUIRE_LOGIN=true`

The web UI shows a login form; `/api` needs a valid `trackactor_session` cookie.
A logged-in user may do anything. An `X-API-Key` still works alongside, for
automation.

### Admin routes

`/api/keys`, `/api/webhooks` and `POST`/`PATCH /api/users` are guarded by
`require_admin`, which passes on **any** of:

1. a matching `X-Admin-Token` header (when `TRACKACTOR_ADMIN_TOKEN` is set), or
2. a logged-in **admin** session, or
3. nothing — only when the API is otherwise unlocked (no key, no login, no token).

So once you turn on `REQUIRE_KEY` or `REQUIRE_LOGIN`, those routes close unless
you also provide the admin token or sign in as an admin.

## Bootstrapping the first admin

```bash
cd backend
python -m app.users add alice --admin
```

`python -m app.users` also has `list` and `passwd <username>`.

## Schema migrations

The schema is managed with Alembic. `init_db()` runs `alembic upgrade head` on
startup and, if it finds a pre-migration database (tables but no
`alembic_version`), stamps it at the baseline first. You never run migrations by
hand for normal upgrades.

To run them manually (e.g. against a fresh Postgres):

```bash
cd backend
TRACKACTOR_DB_URL=postgresql+psycopg://... python -m alembic upgrade head
```
