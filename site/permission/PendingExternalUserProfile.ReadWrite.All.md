# PendingExternalUserProfile.ReadWrite.All

> Allows the app to read and write available properties of pending external user profiles, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PendingExternalUserProfile.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all pending external user profiles
- Description: Allows the app to read and write available properties of pending external user profiles, without a signed-in user.
- ID: 8363c2b8-6ff7-420b-9966-c5884c2d48bc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write pending external user profiles
- Description: Allows the app to read and write available properties of pending external user profiles, on behalf of the signed-in user.
- ID: 93a1fb28-c908-4826-904e-0c74ad352b73
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/directory/deletedItems/{id}` | beta | Application, Delegated | Delegated |  | Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | beta | Application, Delegated | Delegated |  | Restore-MgBetaDirectoryDeletedItem |
| GET | `/directory/pendingExternalUserProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryPendingExternalUserProfile |
| POST | `/directory/pendingExternalUserProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryPendingExternalUserProfile |
| GET | `/directory/pendingExternalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryPendingExternalUserProfile |
| PATCH | `/directory/pendingExternalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectoryPendingExternalUserProfile |
| DELETE | `/directory/pendingExternalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectoryPendingExternalUserProfile |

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
- [physicalOfficeAddress](https://learn.microsoft.com/graph/api/resources/physicalofficeaddress?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
