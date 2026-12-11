# PORTAL-EMBED-001: Portal menu embedding violates the read-only contract

## Error DSL

```log-error-dsl
{"category": "CONTRACT", "causes": ["The menu payload contains secrets or control actions, or CORS/CSP are not read-only."], "code": "PORTAL-EMBED-001", "doNot": ["Do not bypass portal grants, confirmation, read-only CORS or schema validation"], "meaning": "The menu payload contains secrets or control actions, or CORS/CSP are not read-only.", "owner": "wellmanifest/portal", "relatedEventTypes": ["error_raised"], "remediation": ["Read docs/standard and the normative schema", "Correct the document or request and re-run wellman check"], "schema": "wellmanifest.logs/error/v1", "severity": "ERROR", "title": "Portal menu embedding violates the read-only contract", "verification": ["wellman check"], "version": 2}
```

## Situation

The menu payload contains secrets or control actions, or CORS/CSP are not read-only.

## Safe resolution

1. Read `docs/standard` and the normative schema.
2. Correct the document or request and re-run `wellman check`.

## Verification

Run `wellman check`.

## Do not

Do not bypass portal grants, confirmation, read-only CORS or schema validation.
