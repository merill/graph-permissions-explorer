# User.DeleteRestore.All

> Allows the app to delete and restore all users, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User.DeleteRestore.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Delete and restore all users
- Description: Allows the app to delete and restore all users, without a signed-in user.
- ID: eccc023d-eccf-4e7b-9683-8813ab36cecc
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Delete and restore users
- Description: Allows the app to delete and restore all users, on behalf of the signed-in user.
- ID: 4bb440cd-2cf2-4f90-8004-aa2acd2537c5
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated | AgentIdentity.ReadWrite.All (Application) | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| DELETE | `/users/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUser, Remove-MgBetaUser |
| DELETE | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.IdentityParentedBy (Application) |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
