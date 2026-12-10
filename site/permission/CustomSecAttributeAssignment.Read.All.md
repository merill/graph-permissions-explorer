# CustomSecAttributeAssignment.Read.All

> Allows the app to read custom security attribute assignments for all principals in the tenant on behalf of a signed in user.

Source: https://graphpermissions.merill.net/permission/CustomSecAttributeAssignment.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read custom security attribute assignments
- Description: Allows the app to read custom security attribute assignments for all principals in the tenant without a signed in user.
- ID: 3b37c5a4-1226-493d-bec3-5d6c6b866f3f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read custom security attribute assignments
- Description: Allows the app to read custom security attribute assignments for all principals in the tenant on behalf of a signed in user.
- ID: b46ffa80-fe3d-4822-9a1a-c200932d54d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/servicePrincipals(appId='{id}')` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgServicePrincipalByAppId, Get-MgBetaServicePrincipalByAppId |
| GET | `/servicePrincipals/{id}` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| GET | `/users/{id}` | v1.0 | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser |
| GET | `/users/{id}/microsoft.graph.agentUser?$select=id,managerApplications` | v1.0 | Application, Delegated |  | User.ReadBasic.All (Application) |  |
| GET | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |

## Data it exposes

- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
