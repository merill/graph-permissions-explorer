# AgentIdentity.DeleteRestore.All

> Allows the client to delete and restore agent identities on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentity.DeleteRestore.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Delete and restore agent identities
- Description: Allows the client to delete and restore agent identities without a signed-in user.
- ID: 5b016f9b-18eb-41d4-869a-66931914d1c8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Delete and restore agent identities
- Description: Allows the client to delete and restore agent identities on behalf of the signed-in user.
- ID: c8ee41e5-35e7-4fe9-8ecb-93493adcac5b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application, Delegated | Delegated |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals/microsoft.graph.agentIdentity/{id}` | beta | Application, Delegated |  |  |  |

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
