# AutomationIntegrations.ReadWrite.All

> Allows the app to read, create, update, and delete all security automation integrations on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationIntegrations.ReadWrite.All.html
Last changed: 2026-12-08 (new permission)
Data checked: 2026-12-29

## Permission types

### Application

- Display name: Read and write all security automation integrations
- Description: Allows the app to read, create, update, and delete all security automation integrations without a signed-in user.
- ID: 5ed0170d-8ae2-43f6-a16e-fbc0fd016d17
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all security automation integrations
- Description: Allows the app to read, create, update, and delete all security automation integrations on behalf of the signed-in user.
- ID: 7d1a60e9-b608-400d-b8f2-65a95438e96c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/automation/integrations` | beta | Application, Delegated |  | AutomationIntegrations.Read.All (Application) |  |
| POST | `/security/automation/integrations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/integrations/{id}` | beta | Application, Delegated |  | AutomationIntegrations.Read.All (Application) |  |
| PATCH | `/security/automation/integrations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/automation/integrations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/integrations/$count` | beta | Application, Delegated |  | AutomationIntegrations.Read.All (Application) |  |

## Data it exposes

- [integration](https://learn.microsoft.com/graph/api/resources/security-automation-integration?view=graph-rest-1.0)
- [integrationCredentials](https://learn.microsoft.com/graph/api/resources/security-automation-integrationcredentials?view=graph-rest-1.0)
