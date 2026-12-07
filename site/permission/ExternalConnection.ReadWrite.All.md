# ExternalConnection.ReadWrite.All

> Allows the app to read and write all external connections on behalf of a signed-in user. The signed-in user must be an administrator.

Source: https://graphpermissions.merill.net/permission/ExternalConnection.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all external connections
- Description: Allows the app to read and write all external connections without a signed-in user.
- ID: 34c37bc0-2b40-4d5e-85e1-2365cd256d79
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all external connections
- Description: Allows the app to read and write all external connections on behalf of a signed-in user. The signed-in user must be an administrator.
- ID: bbbbd9b3-3566-4931-ac37-2b2180d9e334
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/connections` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgExternalConnection, Get-MgBetaExternalConnection |
| POST | `/external/connections` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | New-MgExternalConnection, New-MgBetaExternalConnection |
| GET | `/external/connections/{id}` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgExternalConnection, Get-MgBetaExternalConnection |
| PATCH | `/external/connections/{id}` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Update-MgExternalConnection, Update-MgBetaExternalConnection |
| DELETE | `/external/connections/{id}` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Remove-MgExternalConnection, Remove-MgBetaExternalConnection |
| POST | `/external/connections/{id}/fullRefresh/end` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) |  |
| POST | `/external/connections/{id}/fullRefresh/start` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) |  |
| GET | `/external/connections/{id}/operations/{id}` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgBetaExternalConnectionOperation, Get-MgExternalConnectionOperation |
| GET | `/external/connections/{id}/schema` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Get-MgExternalConnectionSchema, Get-MgBetaExternalConnectionSchema |
| POST | `/external/connections/{id}/schema` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) |  |
| PATCH | `/external/connections/{id}/schema` | v1.0, beta | Application, Delegated |  | ExternalConnection.ReadWrite.OwnedBy (Application) | Update-MgBetaExternalConnectionSchema, Update-MgExternalConnectionSchema |

## Data it exposes

- [configuration](https://learn.microsoft.com/graph/api/resources/externalconnectors-configuration?view=graph-rest-1.0)
- [connectionOperation](https://learn.microsoft.com/graph/api/resources/externalconnectors-connectionoperation?view=graph-rest-1.0)
- [externalConnection](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalconnection?view=graph-rest-1.0)
- [schema](https://learn.microsoft.com/graph/api/resources/externalconnectors-schema?view=graph-rest-1.0)
