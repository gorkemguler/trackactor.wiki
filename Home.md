Welcome to the trackactor wiki!
<p align="center">
  <img src="https://raw.githubusercontent.com/gorkemguler/trackactor/main/docs/banner.png" alt="trackactor" width="820">
</p>

# trackactor wiki

Keep track of which case you're talking to a threat actor about.

A case lands from your intel platform or SOC tooling. You reach out to the actor
— a forum PM, a Telegram account, an XMPP address, a marketplace chat. Days
later a reply comes back from `@some_handle` and you can't remember which case it
belongs to. trackactor binds the outreach to your existing case ID up front;
when a reply comes in you paste the handle into the lookup box and get the case,
the actor, the linked channels and the conversation so far.

Made for CTI teams, SOC / SOME analysts and anyone doing actor engagement who
needs a paper trail. There's a REST API and outbound webhooks so it drops into
the tooling you already run.

## Start here

- **[[Getting Started]]** — run it in one command, sign in, take the tour
- **[[Configuration]]** — every environment variable and the security postures
- **[[Deployment]]** — Docker Compose, Postgres, healthchecks, hardening

## Reference

- **[[Architecture]]** — the data model, module layout, the auth flow
- **[[API Reference]]** — endpoints, pagination, auth, curl examples
- **[[Importing Cases]]** — MISP / TheHive / STIX field mapping
- **[[Webhooks and API Keys]]** — events, signatures, retries, scopes
- **[[Browser Extension]]** — one-click capture, the lookup bookmarklet
- **[[Contributing]]** — dev setup, tests, migrations, CI

## Status

The [development roadmap](https://github.com/gorkemguler/trackactor/blob/main/CHANGELOG.md)
(phases 1–5) is implemented: reverse lookup, pagination, API keys, webhooks,
sessions + audit trail, exports, platform importers, evidence attachments,
Postgres. Releases are tagged `v0.1.0` … `v0.6.0`.
