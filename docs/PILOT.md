---
{
  "schema": "wellmanifest.docs/document/v2",
  "id": "portal-pilot",
  "kind": "information",
  "version": 1,
  "title": "Portal standard pilot and adoption sequence",
  "status": "accepted",
  "owner": "wellmanifest/portal",
  "scope": "repository",
  "updated": "2026-12-11",
  "source_revision": "d35fdf8635f696b9c55fd284557d32f9a46c3716",
  "priority": "P1",
  "evidence": ["schemas/", "docs/standard/POLICY.md", "errors/"]
}
---

# Portal standard pilot and adoption sequence

<!-- docs:section summary -->
## Cel i wynik

Pilot the standard against real portal components, in order, and correct the standard where mapping exposes missing fields. The pilot keeps the standard free of deployment data.

<!-- docs:section details -->
## Zakres i rozwiązanie

Adoption order:
1. Declare a policy document and validate it against `schemas/portal-policy.schema.json`.
2. Implement read-only observation and the menu payload (`wellmanifest.portal/menu/v1`, CORS read-only, no secrets).
3. Wrap every control surface in the standard request (`wellmanifest.portal/control/v1`): target, action, `confirmation:"explicit"`, capability grant; return a decision and receipt.
4. Emit events/errors through `wellmanifest/logs`; map local codes to the `PORTAL-*` catalog.
5. Project observations, proposals, grants, executions and receipts into `wellmanifest.portal/report/v1` and compose with `wellmanifest/report`.
6. Run conformance in the consumer repository; report deviations in the report's `conformance` object.

Pilot findings and corrections:
- Unit/cron control needs a **scope** (`user|system`); added as an optional target field.
- Cron add/update needs **details** (line/index); added as an optional request field.
- Menu VMs need **stale/ageSeconds** to represent cached observation honestly; added.
- Report needs a **conformance** object for pilot deviations; added.
- Existing UI payloads must be wrapped: a bare `{id, action}` or `{unit, action}` is not a standard control request.


Pilot status (generic): one consumer adapter now emits `wellmanifest.portal/menu/v1` (with `vms.stale/ageSeconds`), exposes `wellmanifest.portal/control/v1` with explicit grant/confirmation/scope/details, and projects `wellmanifest.portal/report/v1` with `conformance` deviations. Recorded deviations: legacy read/control aliases remain for compatibility; the adapter requires the capability grant although the schema marks it optional; request and decision share one schema. These are candidates for the next standard revision.

Pilot correction applied: the request schema now requires the capability grant and no longer carries decision fields; decisions use `wellmanifest.portal/control-decision/v1`. The consumer adapter already denies without a grant and returns a decision-like object. The second consumer now reads the standard menu path with a compatibility fallback; the served widget asset was updated. Both pilot consumers therefore use standard contracts. Legacy aliases remain deprecated for external clients and can be removed in the next major standard revision.

<!-- docs:section validation -->
## Weryfikacja

All schemas and examples validate as JSON; `wellman check` passes; the pilot sequence is exercised by consumer adapters (next step), not by this repository.

<!-- docs:section risks -->
## Ryzyka i następny krok

The standard remains backward-compatible with earlier drafts by keeping new fields optional. Next: implement the first consumer adapter, record deviations in `conformance`, then tighten optional fields only if all pilots comply.
