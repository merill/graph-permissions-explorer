# ExternalConnection.ReadWrite.OwnedBy

> Allows the app to read and write settings of external connections on behalf of a signed-in user. The signed-in user must be an administrator. The app can only read and write settings of connections that it is authorized to.

Source: https://graphpermissions.merill.net/permission/ExternalConnection.ReadWrite.OwnedBy.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write external connections
- Description: Allows the app to read and write external connections without a signed-in user. The app can only read and write external connections that it is authorized to, or it can create new external connections.
- ID: f431331c-49a6-499f-be1c-62af19c34a9d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write external connections
- Description: Allows the app to read and write settings of external connections on behalf of a signed-in user. The signed-in user must be an administrator. The app can only read and write settings of connections that it is authorized to.
- ID: 4082ad95-c812-4f02-be92-780c4c4f1830
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/connections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgExternalConnection, Get-MgBetaExternalConnection |
| POST | `/external/connections` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgExternalConnection, New-MgBetaExternalConnection |
| GET | `/external/connections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgExternalConnection, Get-MgBetaExternalConnection |
| PATCH | `/external/connections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgExternalConnection, Update-MgBetaExternalConnection |
| DELETE | `/external/connections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgExternalConnection, Remove-MgBetaExternalConnection |
| POST | `/external/connections/{id}/fullRefresh/end` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/external/connections/{id}/fullRefresh/start` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/external/connections/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalConnectionOperation, Get-MgExternalConnectionOperation |
| GET | `/external/connections/{id}/quota` | beta | Application | Application |  | Get-MgBetaExternalConnectionQuota |
| GET | `/external/connections/{id}/schema` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgExternalConnectionSchema, Get-MgBetaExternalConnectionSchema |
| POST | `/external/connections/{id}/schema` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/external/connections/{id}/schema` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaExternalConnectionSchema, Update-MgExternalConnectionSchema |

## Data it exposes

- [configuration](https://learn.microsoft.com/graph/api/resources/externalconnectors-configuration?view=graph-rest-1.0)
- [connectionOperation](https://learn.microsoft.com/graph/api/resources/externalconnectors-connectionoperation?view=graph-rest-1.0)
- [connectionQuota](https://learn.microsoft.com/graph/api/resources/externalconnectors-connectionquota?view=graph-rest-1.0)
- [externalConnection](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalconnection?view=graph-rest-1.0)
- [schema](https://learn.microsoft.com/graph/api/resources/externalconnectors-schema?view=graph-rest-1.0)
