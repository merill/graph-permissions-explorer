# AutomationIntegrations.Read.All

> Allows the app to read all security automation integrations on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationIntegrations.Read.All.html
Last changed: 2026-12-08 (new permission)
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Read all security automation integrations
- Description: Allows the app to read all security automation integrations without a signed-in user.
- ID: 5f1239d7-9be2-4dcb-ac48-74f076c9dd93
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read all security automation integrations
- Description: Allows the app to read all security automation integrations on behalf of the signed-in user.
- ID: 850bd696-215d-4432-900e-cab9496ce6b5
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/automation/integrations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/integrations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/integrations/$count` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [integration](https://learn.microsoft.com/graph/api/resources/security-automation-integration?view=graph-rest-1.0)
