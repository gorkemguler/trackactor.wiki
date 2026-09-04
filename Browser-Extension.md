# Browser Extension

`extension/` is an unpacked MV3 extension for Chrome / Edge / Firefox. It files a
case ID or a threat-actor handle into trackactor from the page you're on.

## What it does

- **On a CTI platform page** — the popup pre-fills the case ID from your
  selection, the title from the page, the source platform from the hostname, the
  source URL. Review, save.
- **In a chat on `web.telegram.org`** — a content script reads the open chat's
  `@handle` and title. Tick *Add a contact*, tick *Attribute to an actor*, enter
  the case ID, save. The contact is created and linked in one `/api/capture`
  call.
- **A reply came in** — the *Lookup* tab, or right-click → *Look up in
  trackactor*, resolves a handle to its case.

Nothing is sent anywhere except the trackactor instance you configure.

## Install

1. Run trackactor. Note its URL (`http://localhost:8080` for Docker,
   `http://localhost:5173` in local dev).
2. Chrome / Edge → `chrome://extensions` → enable **Developer mode** →
   **Load unpacked** → select the `extension/` folder.
3. Open the extension's **Settings** and set the trackactor URL. A non-localhost
   URL prompts for host access. If your instance needs an
   [admin token](Configuration#admin-routes) for management routes, put it here
   too — it's stored in the browser and sent as `X-Admin-Token`.

**Firefox**: `about:debugging` → *This Firefox* → *Load Temporary Add-on* → pick
`manifest.json`.

## Permissions

| Permission | Why |
| --- | --- |
| `activeTab`, `scripting` | read the current selection / title when you open the popup |
| `storage` | remember the instance URL and admin token |
| `contextMenus` | the right-click *Look up* entry |
| `host_permissions: http://localhost/*`, `http://127.0.0.1/*` | talk to a local instance |
| `optional_host_permissions: *://*/*` | requested only if you point it at a remote instance |

## Bookmarklet (no install)

`extension/tools/bookmarklet.js` — a readable source, and `bookmarklet.min.txt`
as the one-liner. Edit the `BASE` URL, make a new bookmark, paste the one-liner
as the URL. Select a handle on any page, click it → the lookup opens in a new
tab. The extension's context-menu entry does the same thing if you have it
loaded.
