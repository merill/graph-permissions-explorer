# CustomDetection.Read.All

> Allows the app to read custom detection rules on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CustomDetection.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all custom detection rules
- Description: Allows the app to read custom detection rules without a signed-in user.
- ID: 673a007a-9e0f-4c97-b066-3c0164486909
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read custom detection rules
- Description: Allows the app to read custom detection rules on behalf of the signed-in user.
- ID: b13ff42e-f321-4d7d-a462-141c46a1b832
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/rules/detectionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityRuleDetectionRule |
| GET | `/security/rules/detectionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityRuleDetectionRule |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/security-alert?view=graph-rest-1.0)
- [detectionRule](https://learn.microsoft.com/graph/api/resources/security-detectionrule?view=graph-rest-1.0)
