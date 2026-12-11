---
{
  "schema": "wellmanifest.docs/document/v2",
  "id": "portal-ecosystem-menu",
  "kind": "information",
  "version": 1,
  "title": "Ecosystem menu: orientation, labels and SVG icons",
  "status": "accepted",
  "owner": "wellmanifest/portal",
  "scope": "repository",
  "updated": "2026-12-11",
  "source_revision": "7c5b471411c376b336820b8c6d4a7c00c0c5d0a5",
  "priority": "P1",
  "evidence": ["schemas/portal-ecosystem-menu.schema.json", "examples/ecosystem-menu.example.json"]
}
---

# Ecosystem menu: orientation, labels and SVG icons

<!-- docs:section summary -->
## Cel i wynik

Define a standard for the cross-platform ecosystem navigation used by related sites: icons or labels, top bar or left rail, persisted per user.

<!-- docs:section details -->
## Zakres i rozwiązanie

The document `wellmanifest.portal/ecosystem-menu/v1` describes an ordered item list (`label`, `href`, optional `icon`/`iconPath`, `current`) and preferences: `orientation` (`top|left|auto`), `labels` (`visible|hidden|auto`), `persistence` (`localStorage|url|none`), `responsive`, `accessibility` and `csp` (`scriptSource self|nonce|cdn`, `styleNonce`, `requiresSameOrigin`).

Presentation rules: icons are SVG and inherit `currentColor`; when labels are hidden the accessible name remains on `aria-label` and `title`; orientation switches between a top bar and a left rail; `auto` uses the responsive breakpoint; the choice is stored per user and propagated to cross-domain menu links as `?eco=left&labels=0`; `iconPath` is a validated SVG path and is rendered with `currentColor`; reduced-motion users get no animation; keyboard focus is visible.

CSP: a strict host may allow only nonce-bound styles; the injected menu stylesheet reuses the page nonce, or the host allows the same-origin asset. Do not require `unsafe-inline` for the menu.

Embedding: one script enhances an existing ecosystem `<nav>` by adding icons, labels and two controls (orientation, labels). The implementation must not rewrite links or invent destinations; the item list is the source of truth. Current page is marked with `aria-current="page"`.

<!-- docs:section validation -->
## Weryfikacja

The schema and example validate; the implementation exposes orientation/labels preferences and persists them; keyboard and aria labels are present in both orientations.

<!-- docs:section risks -->
## Ryzyka i następny krok

A menu without icons falls back to accessible initials; do not remove labels without an accessible name. Next: register the document and add a visual regression check for top/left and labels visible/hidden.
