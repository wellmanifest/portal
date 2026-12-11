# PORTAL-REPORT-001: Portal report evidence is incomplete

## Error DSL

```log-error-dsl
{"category": "CONTRACT", "causes": ["A required observations/proposals/grants/executions/receipts array is missing."], "code": "PORTAL-REPORT-001", "doNot": ["Do not bypass portal grants, confirmation, read-only CORS or schema validation"], "meaning": "A required observations/proposals/grants/executions/receipts array is missing.", "owner": "wellmanifest/portal", "relatedEventTypes": ["error_raised"], "remediation": ["Read docs/standard and the normative schema", "Correct the document or request and re-run wellman check"], "schema": "wellmanifest.logs/error/v1", "severity": "ERROR", "title": "Portal report evidence is incomplete", "verification": ["wellman check"], "version": 2}
```

## Situation

A required observations/proposals/grants/executions/receipts array is missing.

## Safe resolution

1. Read `docs/standard` and the normative schema.
2. Correct the document or request and re-run `wellman check`.

## Verification

Run `wellman check`.

## Do not

Do not bypass portal grants, confirmation, read-only CORS or schema validation.
