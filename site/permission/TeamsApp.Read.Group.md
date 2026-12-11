# TeamsApp.Read.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamsApp.Read.Group.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/permissionGrants` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |

## Data it exposes

- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
