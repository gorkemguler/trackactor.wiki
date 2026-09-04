# Importing Cases

`POST /api/import` takes an export from your platform and maps it into a case
with its actors and contacts pre-linked. Mapping is **best-effort** — the
response `notes` list what wasn't mapped so you can fill the gaps by hand.

```json
POST /api/import
{ "platform": "stix", "payload": { … the export, as an object … } }
```

`platform` is `misp`, `thehive` or `stix`. In the UI: the **Import** screen —
pick a source, paste the JSON, review the result and notes.

Import is idempotent on `case_id`: importing the same bundle twice links to the
existing case instead of duplicating it.

## Response

```json
{
  "case": { …full CaseDetail… },
  "case_created": true,
  "actors_created": 1,
  "contacts_created": 2,
  "notes": ["2 actors in the bundle; contacts left unattributed"]
}
```

## Field mapping

### STIX 2.1 bundle (`stix`)

The format OpenCTI and MISP both export.

| trackactor | from |
| --- | --- |
| `case_id` | first `external_reference.external_id`, else the SDO `id` |
| `title` | the SDO `name` |
| `source_url` | first `external_reference.url` |
| case object | first `incident` / `report` / `grouping` / `note` / `x-opencti-case-incident` |
| actors | every `threat-actor` / `intrusion-set` (`aliases` → aliases; `intrusion-set` → type `group`) |
| contacts | `user-account` (`account_login`, telegram/discord detected from `account_type`), `email-addr` (`value`), `url` (`value`) |

Contacts are attributed to the actor **only when the bundle has exactly one**;
otherwise they're left unattributed and a note says so.

### MISP event (`misp`)

Accepts `{"Event": {…}}` or a bare event object.

| trackactor | from |
| --- | --- |
| `case_id` | `Event.uuid`, else `MISP-<Event.id>` |
| `title` | `Event.info` |
| `objective` | `MISP tags: …` from `Event.Tag[].name` |
| actors | `Galaxy` entries whose `type` contains `threat-actor` / `intrusion-set` → each `GalaxyCluster.value`; `meta.synonyms` → aliases |
| contacts | `Attribute` of type `email` / `email-src` / `email-dst` / `email-reply-to` → email; `link` / `url` / `uri` → url |

### TheHive case (`thehive`)

| trackactor | from |
| --- | --- |
| `case_id` | `sourceRef`, else `THEHIVE-<caseId or number>` |
| `title` | `title` |
| `objective` | `description` |
| `priority` | `severity` 1–4 → low / medium / high / critical |
| contacts | `observables[]` / `artifacts[]` with `dataType` `mail` → email, `url` → url, `other` → other |
| actors | **not mapped** — TheHive attribution is free-form; add actors by hand |

## Extending

Add `app/importers/<platform>.py` with a `plan(payload: dict) -> ImportPlan`
function and register it in `app/importers/__init__.py`'s `MAPPERS`. An
`ImportPlan` is a case spec plus lists of actor specs and `(contact, actor_name)`
pairs, plus `notes`. The route applies it through the shared `services.upsert_*`
helpers.
