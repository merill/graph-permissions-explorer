# AppRoleAssignment.ReadWrite.All

> Allows the app to manage permission grants for application permissions to any API (including Microsoft Graph) and application assignments for any app, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AppRoleAssignment.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Manage app permission grants and app role assignments
- Description: Allows the app to manage permission grants for application permissions to any API (including Microsoft Graph) and application assignments for any app, without a signed-in user.
- ID: 06b708a9-e830-4db3-a914-8e69da51d44f
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Manage app permission grants and app role assignments
- Description: Allows the app to manage permission grants for application permissions to any API (including Microsoft Graph) and application assignments for any app, on behalf of the signed-in user.
- ID: 84bccea3-f856-4a8a-967b-dbe0a3d53a64
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

> [!CAUTION]
> Permissions that allow granting authorization, such as *AppRoleAssignment.ReadWrite.All*, allow an application to grant additional privileges to itself, other applications, or any user. Use caution when granting any of these permissions.

## APIs (19)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupAppRoleAssignment, Get-MgBetaGroupAppRoleAssignment |
| POST | `/groups/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgGroupAppRoleAssignment, New-MgBetaGroupAppRoleAssignment |
| DELETE | `/groups/{id}/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupAppRoleAssignment, Remove-MgBetaGroupAppRoleAssignment |
| GET | `/me/appRoleAssignedResources` | beta | Delegated |  | Directory.Read.All (Delegated) | Get-MgBetaUserAppRoleAssignedResource |
| GET | `/me/appRoleAssignments` | v1.0, beta | Application, Delegated | Delegated | Directory.Read.All (Application) | Get-MgUserAppRoleAssignment, Get-MgBetaUserAppRoleAssignment |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/appRoleAssignedTo/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/appRoleAssignments/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalAppRoleAssignedTo, New-MgBetaServicePrincipalAppRoleAssignedTo |
| DELETE | `/servicePrincipals/{id}/appRoleAssignedTo/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalAppRoleAssignedTo, Remove-MgBetaServicePrincipalAppRoleAssignedTo |
| POST | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalAppRoleAssignment, New-MgBetaServicePrincipalAppRoleAssignment |
| DELETE | `/servicePrincipals/{id}/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalAppRoleAssignment, Remove-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/appRoleAssignedResources` | beta | Delegated |  | Directory.Read.All (Delegated) | Get-MgBetaUserAppRoleAssignedResource |
| GET | `/users/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAppRoleAssignment, Get-MgBetaUserAppRoleAssignment |
| POST | `/users/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserAppRoleAssignment, New-MgBetaUserAppRoleAssignment |
| DELETE | `/users/{id}/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAppRoleAssignment, Remove-MgBetaUserAppRoleAssignment |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [appRole](https://learn.microsoft.com/graph/api/resources/approle?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
