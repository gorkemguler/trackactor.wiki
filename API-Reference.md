# API Reference

Everything is under `/api`. The live, always-current schema is at
`/api/docs` (Swagger) and `/api/openapi.json`.

## Auth

Depends on the [[Configuration]] posture:

- **open** (default) — no headers needed
- **`REQUIRE_KEY`** — `X-API-Key: tk_…` on every call; writes need a `write` key
- **`REQUIRE_LOGIN`** — a `trackactor_session` cookie (from `POST /api/auth/login`); an API key also works

Always open: `/api/health`, `/api/meta/enums`, `/api/meta/config`, `/api/docs`.

## Pagination

`/api/cases`, `/api/actors`, `/api/contacts`, `/api/interactions` and `/api/audit`
return an envelope and take `limit` (max 200, default 50) and `offset`:

```json
{ "items": [ … ], "total": 213, "limit": 50, "offset": 0 }
```

## Endpoints

### Lookup & capture

| Method | Path | Notes |
| --- | --- | --- |
| `GET` | `/api/lookup?q=` | resolve a handle / link / alias / case id to the case(s) it belongs to |
| `POST` | `/api/capture` | upsert a case + actor + contact + message and wire the links, in one call (the extension uses this) |
| `POST` | `/api/import` | import from `misp` / `thehive` / `stix` — see [[Importing Cases]] |
| `GET` | `/api/import/platforms` | the accepted `platform` values |

### Cases

| Method | Path | Notes |
| --- | --- | --- |
| `GET` `POST` | `/api/cases` | list (filters: `status`, `priority`, `q`) / create |
| `GET` `PATCH` `DELETE` | `/api/cases/{id}` | one case with actors, contacts, log; `PATCH` accepts `assignee_id` |
| `POST` | `/api/cases/{id}/links` | link an **existing** actor or contact |
| `POST` | `/api/cases/{id}/contacts` | create a channel **and** link it in one step |
| `GET` `POST` | `/api/cases/{id}/interactions` | list / log a message |
| `PATCH` `DELETE` | `/api/cases/{id}/interactions/{iid}` | edit / delete a message |
| `DELETE` | `/api/cases/{id}/links/actor/{aid}` · `/links/contact/{cid}` | unlink |
| `GET` | `/api/cases/{id}/export` | self-contained JSON bundle (case + actors + contacts + log + audit) |

### Actors & contacts

| Method | Path | Notes |
| --- | --- | --- |
| `GET` `POST` | `/api/actors` | list (filters: `q`, `actor_type`) / create (nested `contacts[]` allowed) |
| `GET` `PATCH` `DELETE` | `/api/actors/{id}` | |
| `POST` | `/api/actors/{id}/contacts` | add a channel |
| `GET` | `/api/actors/similar?name=` | near-duplicate check (fuzzy name / alias) |
| `GET` `POST` | `/api/contacts` | list (filters: `q`, `channel_type`, `unattributed`) / create |
| `GET` `PATCH` `DELETE` | `/api/contacts/{id}` | |
| `GET` | `/api/contacts/similar?value=` | contacts that normalise to the same identifier |

### Messages, audit, stats, export

| Method | Path | Notes |
| --- | --- | --- |
| `GET` | `/api/interactions?q=&case_id=&actor_id=&direction=` | search the message log across all cases |
| `GET` | `/api/audit?entity_type=&entity_id=` | the audit trail |
| `GET` | `/api/stats` | dashboard counters |
| `GET` | `/api/export/cases.csv` · `/api/export/interactions.csv` | flat CSV |

### Evidence

| Method | Path | Notes |
| --- | --- | --- |
| `GET` `POST` | `/api/cases/{id}/attachments` | list / upload (multipart: `file`, `tlp`, optional `interaction_id`) |
| `GET` `DELETE` | `/api/attachments/{id}` | download / remove |

### Auth & admin

| Method | Path | Notes |
| --- | --- | --- |
| `POST` | `/api/auth/login` · `/api/auth/logout` | sets / clears the session cookie |
| `GET` | `/api/auth/me` | current user, or 401 |
| `GET` `POST` `PATCH` | `/api/users` | list is open to any authenticated caller; create / edit need admin |
| `GET` `POST` `DELETE` | `/api/keys` | admin-guarded |
| `GET` `POST` `PATCH` `DELETE` | `/api/webhooks` (+ `/events`, `/{id}/test`) | admin-guarded |

## Examples

```bash
# create a case
curl -X POST localhost:8080/api/cases -H 'content-type: application/json' -d '{
  "case_id": "OPENCTI-2026-0042",
  "title": "LockBit affiliate outreach",
  "source_platform": "OpenCTI",
  "status": "awaiting_response"
}'

# a reply came in - which case is this?
curl 'localhost:8080/api/lookup?q=https://t.me/n3tw0rm_deals'

# capture from an alert: case + actor + channel in one shot
curl -X POST localhost:8080/api/capture -H 'content-type: application/json' -d '{
  "case":    {"case_id": "SPLUNK-ES-90871", "title": "Extortion claim", "source_platform": "Splunk ES"},
  "actor":   {"name": "ShadowVault", "actor_type": "group"},
  "contact": {"channel_type": "telegram", "value": "@ShadowVaultSupport"}
}'

# nightly CSV
curl -s localhost:8080/api/export/cases.csv > cases.csv
```
