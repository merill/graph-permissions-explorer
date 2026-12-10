# ExternalConnection.Read.All

> Allows the app to read all external connections on behalf of a signed-in user. The signed-in user must be an administrator.

Source: https://graphpermissions.merill.net/permission/ExternalConnection.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all external connections
- Description: Allows the app to read all external connections without a signed-in user.
- ID: 1914711b-a1cb-4793-b019-c2ce0ed21b8c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all external connections
- Description: Allows the app to read all external connections on behalf of a signed-in user. The signed-in user must be an administrator.
- ID: a38267a5-26b6-4d76-9493-935b7599116b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/connections` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgExternalConnection, Get-MgBetaExternalConnection |
| GET | `/external/connections/{id}` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgExternalConnection, Get-MgBetaExternalConnection |
| GET | `/external/connections/{id}/operations/{id}` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgBetaExternalConnectionOperation, Get-MgExternalConnectionOperation |
| GET | `/external/connections/{id}/schema` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgExternalConnectionSchema, Get-MgBetaExternalConnectionSchema |

## Data it exposes

- [connectionOperation](https://learn.microsoft.com/graph/api/resources/externalconnectors-connectionoperation?view=graph-rest-1.0)
- [externalConnection](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalconnection?view=graph-rest-1.0)
- [schema](https://learn.microsoft.com/graph/api/resources/externalconnectors-schema?view=graph-rest-1.0)
