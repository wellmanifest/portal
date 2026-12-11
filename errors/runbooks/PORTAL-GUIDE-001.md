# PORTAL-GUIDE-001: Unresolved portal solution reference

## Error DSL

```log-error-dsl
{"category": "CONTRACT", "causes": ["A portal solution reference is missing or contradicts the ownership matrix"], "code": "PORTAL-GUIDE-001", "doNot": ["Do not add a second control plane for VMs or host diagnostics", "Do not bypass portalhub control gates"], "meaning": "Portal guidance could not resolve the owning solution for a requested capability.", "owner": "wellmanifest/portal", "relatedEventTypes": ["error_raised"], "remediation": ["Read docs/INFORMATION/PORTAL_SOLUTIONS.md", "Select the owning component and link the portalhub/portalmenu integration"], "schema": "wellmanifest.logs/error/v1", "severity": "ERROR", "title": "Unresolved portal solution reference", "verification": ["wellman check"], "version": 2}
```

## Situation

Portal guidance could not resolve the owning solution for a requested capability.

## Safe resolution

1. Read docs/INFORMATION/PORTAL_SOLUTIONS.md.
2. Select the owning component and link the portalhub/portalmenu integration.

## Verification

Run `wellman check`.

## Do not

Do not add a second control plane for VMs or host diagnostics.
