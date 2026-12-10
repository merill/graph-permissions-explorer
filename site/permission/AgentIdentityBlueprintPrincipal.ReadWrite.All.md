# AgentIdentityBlueprintPrincipal.ReadWrite.All

> Allows the app to read, update, create, and delete agent identity blueprint principals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprintPrincipal.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all agent identity blueprint principals.
- Description: Allows the app to read, update, create, and delete agent identity blueprint principals without a signed-in user.
- ID: 3bc933bc-8b4d-4cb6-ac49-b73774299250
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all agent identity blueprint principals.
- Description: Allows the app to read, update, create, and delete agent identity blueprint principals on behalf of the signed-in user.
- ID: bf2cad6a-9082-438a-9a63-95fa2687af65
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| DELETE | `/servicePrincipals(appId='{id}')/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.DeleteRestore.All (Application) |  |
| PATCH | `/servicePrincipals/{id}/graph.agentIdentityBlueprintPrincipal` | beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.EnableDisable.All (Application) |  |
| PATCH | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0 | Application, Delegated |  | AgentIdentityBlueprintPrincipal.EnableDisable.All (Application) |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.DeleteRestore.All (Application) |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/owners/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/sponsors/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/sponsors/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.Read.All (Application) |  |
| POST | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.Create (Delegated) |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.Read.All (Application) |  |
| PATCH | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.EnableDisable.All (Application) |  |
| DELETE | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.DeleteRestore.All (Application) |  |
| POST | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal/{id}/microsoft.graph.identityGovernance.extend` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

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
