# ExternalUserProfile.ReadWrite.All

> Allows the app to read and write available properties of external user profiles, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ExternalUserProfile.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all external user profiles
- Description: Allows the app to read and write available properties of external user profiles, without a signed-in user.
- ID: 761327c9-d819-4c08-9a5f-874cd2826608
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write external user profiles
- Description: Allows the app to read and write available properties of external user profiles, on behalf of the signed-in user.
- ID: c6068dc7-a791-46a4-a811-b8228e6649ab
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/directory/deletedItems/{id}` | beta | Application, Delegated | Delegated |  | Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | beta | Application, Delegated | Delegated |  | Restore-MgBetaDirectoryDeletedItem |
| GET | `/directory/externalUserProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryExternalUserProfile |
| POST | `/directory/externalUserProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryExternalUserProfile |
| GET | `/directory/externalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryExternalUserProfile |
| PATCH | `/directory/externalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectoryExternalUserProfile |
| DELETE | `/directory/externalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectoryExternalUserProfile |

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
