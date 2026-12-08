# DelegatedPermissionGrant.ReadWrite.All

> Allows the app to manage permission grants for delegated permissions exposed by any API (including Microsoft Graph), on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/DelegatedPermissionGrant.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Manage all delegated permission grants
- Description: Allows the app to manage permission grants for delegated permissions exposed by any API (including Microsoft Graph), without a signed-in user.
- ID: 8e8e4742-1d95-4f68-9d56-6ee75648c72a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Manage all delegated permission grants
- Description: Allows the app to manage permission grants for delegated permissions exposed by any API (including Microsoft Graph), on behalf of the signed in user.
- ID: 41ce6ca6-6826-4807-84f1-1c82854f7ee5
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/inheritedoauth2permissiongrants` | v1.0, beta | Delegated |  | Directory.Read.All (Delegated) |  |
| GET | `/me/oauth2PermissionGrants` | v1.0, beta | Delegated |  | Directory.Read.All (Delegated) | Get-MgUserOauth2PermissionGrant, Get-MgBetaUserOauth2PermissionGrant |
| GET | `/oauth2PermissionGrants` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgOauth2PermissionGrant, Get-MgBetaOauth2PermissionGrant |
| POST | `/oauth2PermissionGrants` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgOauth2PermissionGrant, New-MgBetaOauth2PermissionGrant |
| GET | `/oauth2PermissionGrants/{id}` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgOauth2PermissionGrant, Get-MgBetaOauth2PermissionGrant |
| PATCH | `/oauth2PermissionGrants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgOauth2PermissionGrant, Update-MgBetaOauth2PermissionGrant |
| DELETE | `/oAuth2PermissionGrants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgOauth2PermissionGrant, Remove-MgBetaOauth2PermissionGrant |
| GET | `/oauth2PermissionGrants/delta` | v1.0, beta | Application |  | Directory.Read.All (Application) | Get-MgOauth2PermissionGrantDelta, Get-MgBetaOauth2PermissionGrantDelta |
| GET | `/servicePrincipals(appId='{id}')/oauth2PermissionGrants` | v1.0 | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/serviceprincipals(appid={id})/inheritedoauth2permissiongrants` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/serviceprincipals/{id}/inheritedoauth2permissiongrants` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/oauth2PermissionGrants` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgServicePrincipalOauth2PermissionGrant, Get-MgBetaServicePrincipalOauth2PermissionGrant |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/inheritedOauth2PermissionGrants` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/users/{id}/oauth2PermissionGrants` | v1.0, beta | Delegated |  | Directory.Read.All (Delegated) | Get-MgUserOauth2PermissionGrant, Get-MgBetaUserOauth2PermissionGrant |

## Data it exposes

- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [oAuth2PermissionGrant](https://learn.microsoft.com/graph/api/resources/oauth2permissiongrant?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
