# ExternalUserProfile.Read.All

> Allows the app to read available properties of external user profiles, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ExternalUserProfile.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all external user profiles
- Description: Allows the app to read available properties of external user profiles, without a signed-in user.
- ID: 1987d7a0-d602-4262-ab90-cfdd43b37545
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read external user profiles
- Description: Allows the app to read available properties of external user profiles, on behalf of the signed-in user.
- ID: 47167bec-55a7-4caf-9ecc-8d4566e3cfb1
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
| GET | `/directory/externalUserProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryExternalUserProfile |
| GET | `/directory/externalUserProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryExternalUserProfile |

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
