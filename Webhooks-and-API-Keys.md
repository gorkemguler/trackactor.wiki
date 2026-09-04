# Webhooks and API Keys

Manage both from **Settings** in the UI, or the endpoints below. Both are
[admin-guarded](Configuration#admin-routes).

## API keys

```bash
curl -X POST localhost:8080/api/keys \
  -H "X-Admin-Token: $ADMIN" -H 'content-type: application/json' \
  -d '{"label": "soar-prod", "scope": "write"}'
```

The response includes `key` — the full `tk_…` string — **once**. It's stored as
a sha256 hash; there's no way to see it again. Send it as `X-API-Key` on every
call.

| Scope | Can |
| --- | --- |
| `read` | `GET` / `HEAD` |
| `write` | anything |

`DELETE /api/keys/{id}` revokes a key (the row is kept, `revoked = true`, so it
still shows in the list). `last_used_at` updates on each authenticated call.

## Webhooks

trackactor `POST`s to your endpoint on the events you subscribe to. Delivery
runs in a background task — it never blocks or fails the request that triggered
it — and is retried up to three times with backoff. `last_status`,
`last_attempt_at` and `failure_count` are tracked on the webhook row.

```bash
curl -X POST localhost:8080/api/webhooks \
  -H "X-Admin-Token: $ADMIN" -H 'content-type: application/json' \
  -d '{"url": "https://hooks.example/trackactor",
       "secret": "whsec_...",
       "events": ["interaction.inbound", "case.status_changed"]}'
```

Use `["*"]` for all events. `POST /api/webhooks/{id}/test` sends a `ping`
synchronously and returns `{ "ok": true, "status": 200 }`.

### Events

| Event | Fires when |
| --- | --- |
| `interaction.inbound` | an inbound message is logged |
| `interaction.outbound` | an outbound message is logged |
| `case.status_changed` | a case's `status` changes (incl. the auto `awaiting_response → responded`) |
| `case.created` | a case is created (via the API, capture or import) |

### Payload

```json
{
  "event": "interaction.inbound",
  "at": "2026-09-04T09:12:00+00:00",
  "data": {
    "case": {"id": 3, "case_id": "OPENCTI-2026-0042", "title": "…",
             "status": "responded", "priority": "high", "source_platform": "OpenCTI"},
    "interaction": {"id": 12, "direction": "inbound", "summary": "…",
                    "occurred_at": "…", "contact": "@handle"}
  }
}
```

`case.*` events have no `interaction` key.

### Verifying the signature

Every delivery carries `X-Trackactor-Signature: sha256=<hmac>` — HMAC-SHA256 of
the **raw request body** with your webhook secret.

```python
import hmac, hashlib

def valid(raw_body: bytes, header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header)
```

See [`docs/integrations`](https://github.com/gorkemguler/trackactor/tree/main/docs/integrations)
for n8n / Tines / Slack recipes.
