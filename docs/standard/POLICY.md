---
{
  "schema": "wellmanifest.docs/document/v2",
  "id": "portal-standard",
  "kind": "information",
  "version": 1,
  "title": "Portal standard policy",
  "status": "accepted",
  "owner": "wellmanifest/portal",
  "scope": "repository",
  "updated": "2026-12-11",
  "source_revision": "e33f38da58eddf710d8841372e9b027cb3225b32",
  "priority": "P1",
  "evidence": ["dsl-manifest.json", "schemas/"]
}
---

# Portal standard policy

<!-- docs:section summary -->
## Cel i wynik

Define a portable standard for portals: discovery, read-only menu embedding, observation and explicitly granted control across heterogeneous local services. The pack defines semantics and contracts only; it ships no runtime and contains no deployment-specific data.

<!-- docs:section details -->
## Zakres i rozwiązanie

Effect model: **OBSERVE → PROPOSE → GRANT → EXECUTE → RECEIPT**. Observation is read-only and may be served cross-origin; control is a capability with explicit confirmation and a receipt.

DSL operations (stable URIs):
- `proc://portal/discover/v1`, `proc://portal/menu/get/v1`, `proc://portal/observe/v1` — read-only observation.
- `proc://portal/control/request/v1`, `proc://portal/control/decision/v1` — granted control.
- `proc://portal/embed/snippet/v1` — presentation only.
- `proc://portal/report/project/v1` — report projection.

Normative documents: `schemas/portal-policy.schema.json`, `schemas/portal-menu.schema.json`, `schemas/portal-control.schema.json` (request, grant required), `schemas/portal-control-decision.schema.json`, `schemas/portal-report.schema.json`; examples validate against them.

Menu: `wellmanifest.portal/menu/v1` contains generated time, aggregate health, portals (`name`, `kind` ui/api/control, `urls` loopback/lan/tailscale/tls) and an optional VMs summary with `stale`/`ageSeconds`. It carries no secrets and no control actions. `observation.menu.readOnly` MUST be true; CORS is `none` or `read-only`. Embedding is one script/element in the target layout with CSP allowing the asset origin (`script-src`) and observation origin (`connect-src`). API-only services consume the payload and do not embed a widget.

Control: default `deny`; the request requires `grant=capability://portal/control/v1`; it includes target (`vm|unit|cron`) with optional `scope` (`user|system`) for units/cron, optional `details` (line/index) for cron edits, action, `confirmation:"explicit"`, and `capability://portal/control/v1`; scopes are `loopback` and/or `token`. Actions are limited to advertised VM capabilities or an explicit unit allowlist. Cron edits are limited to the user crontab and one managed file; every write keeps a backup. A decision document (`wellmanifest.portal/control-decision/v1`) carries allow/deny, reason, code and receipt. Every execution emits a receipt.

Logs: event types `portal.observed|proposed|granted|executed|receipt|denied`; diagnostic codes `PORTAL-SCHEMA-001`, `PORTAL-CONTROL-001`, `PORTAL-EMBED-001`, `PORTAL-OBSERVE-001`, `PORTAL-REPORT-001` with one runbook each under `errors/`, following `wellmanifest.logs/contract/v0.5`.

Report: `wellmanifest.portal/report/v1` contains `reportId`, `scope` (repository/organization), `generatedAt`, and the required arrays `observations`, `proposals`, `grants`, `executions`, `receipts`. It composes with `wellmanifest/report` and never claims execution or merge authority.

Forbidden by default: `implicit_control`, `secrets_in_menu`, `cross_origin_control`, `control_without_receipt`.

<!-- docs:section validation -->
## Weryfikacja

`wellman check` passes; all schemas and examples are valid JSON; no runtime is shipped.

<!-- docs:section risks -->
## Ryzyka i następny krok

Implementations may already own stricter policies; compose, do not replace. Next: add schema conformance to consumer CI and register the pack for adoption.
