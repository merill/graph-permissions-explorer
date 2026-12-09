# PendingExternalUserProfile.Read.All

> Allows the app to read available properties of pending external user profiles, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PendingExternalUserProfile.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all pending external user profiles
- Description: Allows the app to read available properties of pending external user profiles, without a signed-in user.
- ID: bdfb26d9-bb36-49be-9b4c-b8cbf4b05808
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read pending external user profiles
- Description: Allows the app to read available properties of pending external user profiles, on behalf of the signed-in user.
- ID: d88fd3fb-53d3-4c1c-8c39-787fcac2ed7a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/deletedItems/{id}` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItem |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsUser |
| GET | `/directory/pendingExternalUserProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryPendingExternalUserProfile |
| GET | `/directory/pendingExternalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryPendingExternalUserProfile |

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
