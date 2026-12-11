---
{
  "schema": "wellmanifest.docs/document/v2",
  "id": "portal-solutions",
  "kind": "information",
  "version": 1,
  "title": "Portal solutions: which component to use",
  "status": "accepted",
  "owner": "wellmanifest/portal",
  "scope": "repository",
  "updated": "2026-12-11",
  "source_revision": "95b092219400cd294a4759e4ab5a1b183cd2de1d",
  "priority": "P1",
  "evidence": [
    "https://pypi.org/project/portalhub/",
    "https://pypi.org/project/portalmenu/",
    "https://github.com/semcod/portalhub",
    "https://github.com/semcod/portalmenu"
  ]
}
---

# Portal solutions: which component to use

<!-- docs:section summary -->
## Cel i wynik

One place to decide which portal component to use: **Portalhub** for discovery, API, host/VM observation and guarded control; **Portalmenu** for embedding the shared menu in existing HTML applications. Both are published and can be used independently; neither replaces the owner of a control plane such as willmux, fixos, planfile or uribus.

<!-- docs:section details -->
## Zakres i rozwiązanie

| Need | Use | Notes |
| --- | --- | --- |
| Discover local portals, subdomains, Docker ports | **portalhub** | ss + Docker + /etc/hosts; dashboard; /api/menu and /api/state |
| Menu of all portals inside an existing UI | **portalmenu** | One script tag; <portal-menu>; reads /api/menu with CORS |
| Host/VM observation and guarded actions | **portalhub** | VM actions proxy to willmux; boot/cron panel; loopback/token gates |
| VM list and full VM control UI | **willmux** /vms | willmux is the owner; portalhub must not duplicate control logic |
| Host diagnostics and remediation | **fixos / hostguard** | portalhub should consume their output; no second diagnostic engine |
| Tickets, plans, sprints | **planfile / subactor** | portalhub and portalmenu only link or read |
| Audit/event lineage | **uribus / URTLog** | Do not create a parallel event log |

Integration patterns:
- HTML/JS: script src="<hub>/portalmenu.js" with data-portalmenu-hub="<hub>" defer; or window.PortalMenu.create({hub}).
- Python: pip install portalmenu; portalmenu snippet|inject|serve; WSGI PortalMenuMiddleware; ASGI PortalMenuASGIMiddleware.
- Node: packages/node exports snippet/injectHtml; PHP: Semcod\PortalMenu\PortalMenu.
- API-only services: call GET <hub>/api/menu (CORS, read-only); they do not embed the widget.
- Deployment: pip install portalhub, portalhub serve or systemd/portalhub.service; the hub serves /portalmenu.js and lists copy-ready snippets at /integrations.

Security: /api/menu is read-only with Access-Control-Allow-Origin: *; control endpoints require loopback or PORTALHUB_TOKEN, confirm:true; systemd actions require PORTALHUB_SYSTEM_CONTROL=1; cron edits are limited to the user crontab and /etc/cron.d/portalhub-managed with backups in ~/.local/state/portalhub/backups/.

Limits and roadmap: Portalmenu is not auto-injected into every UI; each owning repository adds the one-line tag (CSP permitting). npm/Packagist publication and a portalmenu 0.1.2 version fix remain. Portalhub VMs are a stale-while-revalidate cache; willmux remains the source of truth.

<!-- docs:section validation -->
## Weryfikacja

Published artifacts: portalhub 0.2.3 and portalmenu 0.1.1 on PyPI; /api/menu returns 76 portals and 38 VMs on the reference host; /portalmenu.js and /integrations return 200; /boot returns 200; wellman check on portalhub/portalmenu reports 0 errors. This repository carries guidance only; it has no runtime.

<!-- docs:section risks -->
## Ryzyka i następny krok

Embedding requires changes in each UI's owning repository (Subactor Platform, willmux, SHS, twinpilot) and CSP review. npm/Packagist credentials are external. Next: one-line PRs per UI, deprecate the old portahub PyPI project, and move host diagnostics from portalhub to fixos/hostguard outputs.
