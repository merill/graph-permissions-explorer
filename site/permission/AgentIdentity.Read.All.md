# AgentIdentity.Read.All

> Allows the client to read all agent identities on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentity.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all agent identities
- Description: Allows the app to read all agent identities without a signed-in user.
- ID: b2b8f011-2898-4234-9092-5059f6c1ebfa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all agent identities
- Description: Allows the client to read all agent identities on behalf of the signed-in user.
- ID: 5e850691-d86a-4b24-bfa6-8a52fb37a0c1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItem, Get-MgBetaDirectoryDeletedItem |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsAdministrativeUnit, Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsApplication, Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsGroup, Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsServicePrincipal, Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsUser, Get-MgBetaDirectoryDeletedItemAsUser |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/memberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/ownedObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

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
