# AgentIdentityBlueprint.DeleteRestore.All

> Allows deleting or restoring agent identity blueprints on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprint.DeleteRestore.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Delete and restore agent identity blueprints.
- Description: Allows deleting or restoring agent identity blueprints without a signed-in user.
- ID: 3f80b699-6405-4e36-a4df-4f19950ff91e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Delete and restore agent identity blueprints.
- Description: Allows deleting or restoring agent identity blueprints on behalf of the signed-in user.
- ID: f12ba1f6-afb7-4685-9a30-21e8c3f551d8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaApplicationFederatedIdentityCredential |
| DELETE | `/applications/{id}/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/unsetVerifiedPublisher` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application, Delegated | Delegated |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |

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
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
