# Architecture

FastAPI + SQLAlchemy + Alembic on the backend, React + TypeScript + Vite on the
frontend, SQLite by default (Postgres supported).

## Data model

```
Case ──< CaseActor >── Actor ──< Contact
  │                              (channel identifier, stored normalised)
  ├──< CaseContact >── Contact
  ├──< Interaction  (inbound/outbound message, optional Contact)
  └──< Attachment   (evidence file, TLP + sha256, optional Interaction)

User ──< Session
AuditEvent   (append-only; user_label denormalised so it survives deletion)
ApiKey       (sha256 of the key; scope read|write)
Webhook      (url, secret, events[])
```

| Entity | Meaning |
| --- | --- |
| **Case** | a tracked engagement, keyed by your external `case_id` + source platform. Carries an assignee and a creator. |
| **Actor** | a threat actor / group / persona, aliases, a TLP marking. |
| **Contact** | one communication identifier belonging to an actor. Stored raw **and** normalised so `t.me/x`, `@x` and `tg://resolve?domain=x` all match. |
| **Interaction** | an inbound or outbound message logged against a case (and optionally a contact). |
| **Attachment** | an evidence file on a case (or a single interaction), with a TLP marking and a sha256. |

A case links to one or more actors **and/or** directly to specific contacts, so a
reply resolves even when the inbound identifier isn't attributed to an actor yet.

### Small behaviours worth knowing

- Logging an **inbound** message on a case that is `awaiting_response` flips it
  to `responded`.
- Logging a message touches `Contact.last_seen` and the actor's `last_seen`.
- Every create / update / delete on a case or actor (and captures, imports,
  attachments) writes an `AuditEvent` with a before/after diff and the acting
  user.

## Identifier normalisation

`app/normalize.py`. `normalize_identifier()` lower-cases and canonicalises:

| Input | Normalised |
| --- | --- |
| `https://t.me/Acid_Burn/` | `acid_burn` |
| `@Acid_Burn` | `acid_burn` |
| `tg://resolve?domain=Acid_Burn` | `acid_burn` |
| `mailto:Broker@XMPP.is` | `broker@xmpp.is` |
| `EXPLOIT.IN/profile/1337` | `exploit.in/profile/1337` |

The normalised form is what's stored on `Contact.normalized` (indexed) and what
`/api/lookup` and the dedup checks compare against.

## Backend layout (`backend/app/`)

| Module | Responsibility |
| --- | --- |
| `main.py` | app wiring, CORS, the global `auth_gate` dependency, `/api/health`, `/api/meta/*` |
| `config.py` | settings from env / `.env` |
| `database.py` | engine + session factory; `init_db()` runs Alembic |
| `models.py` | SQLAlchemy ORM models |
| `schemas.py` | Pydantic request/response models, the generic `Page[T]` |
| `routers/` | one module per resource |
| `services.py` | shared upsert logic (case + actor + contact + interaction) used by `capture` and `import` |
| `serializers.py` | ORM → response schema helpers (computed / joined fields) |
| `security.py` | key generation & hashing, password hashing, sessions, `auth_gate`, `require_admin` |
| `audit.py` | `record()` + `diff()` for the audit trail |
| `events.py` | outbound webhook fan-out (background task, HMAC-signed, retried) |
| `storage.py` | on-disk blob storage for attachments (swap the 3 functions for S3) |
| `activity.py` | `touch_seen()` |
| `importers/` | `misp`, `thehive`, `stix` mappers → an `ImportPlan` |
| `normalize.py` | identifier canonicalisation |

## Request / auth flow

```
request
  → CORSMiddleware
  → auth_gate  (global dependency)
       require_key / require_login off → pass
       else: valid session cookie? → set request.state.user, pass
             else valid X-API-Key?  → check scope for writes, pass
             else → 401
  → router dependencies  (e.g. require_admin on /api/keys)
  → handler
       record(...) writes an AuditEvent on the same session
       events.emit(...) queues webhook delivery as a BackgroundTask
  → response
  → background tasks run  (webhook POSTs, their own DB session)
```

## Frontend layout (`frontend/src/`)

- `App.tsx` — routing, the `Enums` / `User` contexts, the login gate
- `api.ts` — `fetch` wrapper (`useApi` hook, `api.get/post/patch/del/upload`)
- `pages/` — one component per screen
- `History.tsx`, `Evidence.tsx` — panels reused on case & actor detail
- `ui.tsx` — badges, modal, pager, tag input, date formatting
- `styles.css` — one dark "SOC console" stylesheet
