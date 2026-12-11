# PORTAL-SCHEMA-001: Portal document failed schema validation

## Error DSL

```log-error-dsl
{"category": "CONTRACT", "causes": ["A policy, menu, control or report document does not match its normative schema."], "code": "PORTAL-SCHEMA-001", "doNot": ["Do not bypass portal grants, confirmation, read-only CORS or schema validation"], "meaning": "A policy, menu, control or report document does not match its normative schema.", "owner": "wellmanifest/portal", "relatedEventTypes": ["error_raised"], "remediation": ["Read docs/standard and the normative schema", "Correct the document or request and re-run wellman check"], "schema": "wellmanifest.logs/error/v1", "severity": "ERROR", "title": "Portal document failed schema validation", "verification": ["wellman check"], "version": 2}
```

## Situation

A policy, menu, control or report document does not match its normative schema.

## Safe resolution

1. Read `docs/standard` and the normative schema.
2. Correct the document or request and re-run `wellman check`.

## Verification

Run `wellman check`.

## Do not

Do not bypass portal grants, confirmation, read-only CORS or schema validation.
