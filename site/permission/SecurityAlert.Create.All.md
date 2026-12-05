# SecurityAlert.Create.All

> Allows the app to create security alerts, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityAlert.Create.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Create security alerts
- Description: Allows the app to create security alerts, without a signed-in user.
- ID: 06870c4c-7370-4a2a-ad10-239a337af816
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Create security alerts
- Description: Allows the app to create security alerts, on behalf of the signed-in user.
- ID: 7417b8c6-a088-4c4c-99c7-bca9ab3eb9ba
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/alerts_v2` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityAlertV2 |
| POST | `/security/alerts_v2/createAlert` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaCreateSecurityAlert |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/security-alert?view=graph-rest-1.0)
- [createAlertInput](https://learn.microsoft.com/graph/api/resources/security-createalertinput?view=graph-rest-1.0)
- [entityDefinitionInput](https://learn.microsoft.com/graph/api/resources/security-entitydefinitioninput?view=graph-rest-1.0)
- [manualAlert](https://learn.microsoft.com/graph/api/resources/security-manualalert?view=graph-rest-1.0)
