# CloudPC.ReadWrite

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/CloudPC.ReadWrite.html
Data checked: 2026-12-16

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/cloudPcPools` | beta | Delegated | Delegated |  |  |
| GET | `/me/cloudPcPools/{id}` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [cloudPcPool](https://learn.microsoft.com/graph/api/resources/cloudpcpool?view=graph-rest-1.0)
