# PORTAL-CONTROL-001: Portal control request was not granted

## Error DSL

```log-error-dsl
{"category": "CONTRACT", "causes": ["A control request lacks explicit confirmation, the capability grant, or an allowed scope."], "code": "PORTAL-CONTROL-001", "doNot": ["Do not bypass portal grants, confirmation, read-only CORS or schema validation"], "meaning": "A control request lacks explicit confirmation, the capability grant, or an allowed scope.", "owner": "wellmanifest/portal", "relatedEventTypes": ["error_raised"], "remediation": ["Read docs/standard and the normative schema", "Correct the document or request and re-run wellman check"], "schema": "wellmanifest.logs/error/v1", "severity": "ERROR", "title": "Portal control request was not granted", "verification": ["wellman check"], "version": 2}
```

## Situation

A control request lacks explicit confirmation, the capability grant, or an allowed scope.

## Safe resolution

1. Read `docs/standard` and the normative schema.
2. Correct the document or request and re-run `wellman check`.

## Verification

Run `wellman check`.

## Do not

Do not bypass portal grants, confirmation, read-only CORS or schema validation.
