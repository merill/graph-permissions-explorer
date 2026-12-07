# AgentIdentityBlueprint.Read.All

> Allows the client to read all agent identity blueprints on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprint.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all agent identity blueprints
- Description: Allows the client to read all agent identity blueprints without a signed-in user.
- ID: 7547a7d1-36fa-4479-9c31-559a600eaa4f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all agent identity blueprints
- Description: Allows the client to read all agent identity blueprints on behalf of the signed-in user.
- ID: 26512dc8-1364-4e9f-867c-6d8b22a9e162
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications(appId='{id}')/federatedIdentityCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/federatedIdentityCredentials` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaApplicationFederatedIdentityCredential |
| GET | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaApplicationFederatedIdentityCredential |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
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
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [inheritablePermission](https://learn.microsoft.com/graph/api/resources/inheritablepermission?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
