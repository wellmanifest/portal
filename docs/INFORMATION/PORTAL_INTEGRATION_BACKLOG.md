---
{
  "schema": "wellmanifest.docs/document/v2",
  "id": "portal-integration-backlog",
  "kind": "information",
  "version": 1,
  "title": "Portalmenu integration backlog per UI",
  "status": "accepted",
  "owner": "wellmanifest/portal",
  "scope": "repository",
  "updated": "2026-12-11",
  "source_revision": "95b092219400cd294a4759e4ab5a1b183cd2de1d",
  "priority": "P1",
  "evidence": [
    "https://github.com/semcod/portalhub",
    "https://github.com/semcod/portalmenu",
    "http://192.168.188.212:18880/integrations"
  ]
}
---

# Portalmenu integration backlog per UI

<!-- docs:section summary -->
## Cel i wynik

Delegate the one-line Portalmenu integration to the owning UI repositories. Portalhub already serves the widget and the data contract; no UI is auto-injected because each layout belongs to another repository and may need a CSP change.

<!-- docs:section details -->
## Zakres i rozwiązanie

| UI | Port | Owning repository | Integration point | Status |
| --- | --- | --- | --- | --- |
| Subactor Platform | 18081 | subactor/platform | base HTML layout before `</body>` | ticket needed |
| willmux / VMs | 7070 | heyasa/willmux | page layout; verify VNC overlay | ticket needed |
| SHS console | 18888 | heyasa/self-healing-sandboxes | console layout | ticket needed |
| twinpilot | 8090 | heyasa/twinpilot | page layout | ticket needed |
| planfile | 18769 | semcod/planfile | API-only: use `GET /api/menu`, no widget | N/A |
| connect-* / identification | 8094-8121 | maskservice | product UIs; add only where a shared menu is wanted | optional |

Canonical snippet (hub-hosted widget; no CDN):
```html
<script src="http://192.168.188.212:18880/portalmenu.js"
        data-portalmenu-hub="http://192.168.188.212:18880" defer></script>
```
Use `http://127.0.0.1:18880` for loopback-only pages. Options: `data-position`, `data-theme`, `data-title`, `data-inline="1"`, `data-kinds="ui,api"`.

Checklist per UI:
1. Add the one line to the shared layout, not to individual pages.
2. Allow the hub origin in CSP (`script-src` and `connect-src`).
3. Verify the floating menu, `/api/menu` 200 and no console errors.
4. Rollback: remove the line (no data migration).

Ownership rules: willmux remains the VM control owner; portalhub only proxies and summarizes. Host diagnostics remain with fixos/hostguard; tickets remain with planfile/subactor; events remain with uribus/URTLog. Do not create a second control plane while adding the menu.

<!-- docs:section validation -->
## Weryfikacja

`http://192.168.188.212:18880/integrations` lists every UI with a copy-ready tag; `/portalmenu.js` returns 200; `/api/menu` returns 76 portals/38 VMs; each UI PR must be validated in its own repository (`wellman check`, tests, CSP review) before merge.

<!-- docs:section risks -->
## Ryzyka i następny krok

CSP and SPA routing can hide a script or break the overlay; test on the real page. Do not inject into API-only services. Next: open one-line PRs in the four owning repositories, then mark this backlog complete; keep Portalhub/Portalmenu releases independent.
