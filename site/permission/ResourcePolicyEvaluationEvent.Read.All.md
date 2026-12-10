# ResourcePolicyEvaluationEvent.Read.All

> Allows the app to read and query Entra Resource Policy evaluation audit events for your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyEvaluationEvent.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all resource policy evaluation events
- Description: Allows the app to read and query Entra Resource Policy evaluation audit events for your organization, without a signed-in user.
- ID: 80e08075-4d97-48e8-a02b-4364b3266255
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read resource policy evaluation events
- Description: Allows the app to read and query Entra Resource Policy evaluation audit events for your organization, on behalf of the signed-in user.
- ID: df7ed80a-08e9-4d9a-912d-e610e98fea4f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/auditLogs/resourcePolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/auditLogs/resourcePolicy/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [resourcePolicyEvaluationEvent](https://learn.microsoft.com/graph/api/resources/resourcepolicyevaluationevent?view=graph-rest-1.0)
