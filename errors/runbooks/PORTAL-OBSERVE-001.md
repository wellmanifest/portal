# PORTAL-OBSERVE-001: Portal observation source is unavailable

## Error DSL

```log-error-dsl
{"category": "RUNTIME", "causes": ["A declared observation source cannot be reached or did not answer in time."], "code": "PORTAL-OBSERVE-001", "doNot": ["Do not bypass portal grants, confirmation, read-only CORS or schema validation"], "meaning": "A declared observation source cannot be reached or did not answer in time.", "owner": "wellmanifest/portal", "relatedEventTypes": ["error_raised"], "remediation": ["Read docs/standard and the normative schema", "Correct the document or request and re-run wellman check"], "schema": "wellmanifest.logs/error/v1", "severity": "ERROR", "title": "Portal observation source is unavailable", "verification": ["wellman check"], "version": 2}
```

## Situation

A declared observation source cannot be reached or did not answer in time.

## Safe resolution

1. Read `docs/standard` and the normative schema.
2. Correct the document or request and re-run `wellman check`.

## Verification

Run `wellman check`.

## Do not

Do not bypass portal grants, confirmation, read-only CORS or schema validation.
