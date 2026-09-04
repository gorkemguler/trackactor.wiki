# Contributing

## Dev setup

```bash
# backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt ruff
python -m app.seed
uvicorn app.main:app --reload --port 8000

# frontend
cd frontend
npm install
npm run dev
```

## Checks (what CI runs)

```bash
# backend
cd backend
ruff check .
python -m alembic upgrade head        # migrations apply from scratch
pytest -q

# frontend
cd frontend
npm run build                         # tsc --noEmit + vite build
```

`ruff.toml` holds the lint config. CI (`.github/workflows/ci.yml`) runs the
backend suite against **SQLite and Postgres**, builds the frontend, builds both
Docker images and boots the backend container to hit `/api/health`.

## Database changes

The schema is Alembic-managed. After editing `app/models.py`:

```bash
cd backend
python -m alembic revision -m "what changed"
# edit the new file in alembic/versions/ ; keep revision ids like 000N_slug
python -m alembic upgrade head
```

Migrations use `render_as_batch=True` so SQLite `ALTER` works. Tests build the
schema with `Base.metadata.create_all`, so keep the migration and the models in
step.

## Layout

See [[Architecture]] for the module map. In short: routers stay thin, shared
write logic lives in `services.py`, and `audit` / `events` / `storage` /
`security` are each isolated.

## Adding an importer

`app/importers/<name>.py` with `plan(payload: dict) -> ImportPlan`, registered in
`app/importers/__init__.py`. See [[Importing Cases]] and `tests/test_phase5.py`
for the fixture style.

## Conventions

- Python: ruff-formatted, type hints, ~100 col.
- Commit messages: `area: summary`, imperative. One logical change per commit.
- Every write endpoint records an `AuditEvent` and, where relevant, emits a
  webhook event.
- New settings go in `config.py` **and** `backend/.env.example`.
