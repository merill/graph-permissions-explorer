# AgentIdentityBlueprint.ReadWrite.All

> Allows the client to read, update, create, and delete agent identity blueprints on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprint.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all agent identity blueprints.
- Description: Allows the client to read, update, create, and delete agent identity blueprints without a signed-in user.
- ID: 7fddd33b-d884-4ec0-8696-72cff90ff825
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all agent identity blueprints.
- Description: Allows the client to read, update, create, and delete agent identity blueprints on behalf of the signed-in user.
- ID: 4fd490fc-1467-48eb-8a4c-421597ab0402
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (29)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/applications(appId='{id}')/federatedIdentityCredentials` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Create (Delegated) |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials(name='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.AddRemoveCreds.All (Delegated) |  |
| DELETE | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.DeleteRestore.All (Delegated) |  |
| PATCH | `/applications(uniqueName='{id}')/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/federatedIdentityCredentials` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Create (Delegated) | New-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/federatedIdentityCredentials(name='{id}')` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaApplicationFederatedIdentityCredentialByName |
| PATCH | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.AddRemoveCreds.All (Delegated) | Update-MgBetaApplicationFederatedIdentityCredential |
| DELETE | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.DeleteRestore.All (Delegated) | Remove-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.AddRemoveCreds.All (Application) |  |
| DELETE | `/applications/{id}/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.DeleteRestore.All (Application) |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/addKey` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.AddRemoveCreds.All (Application) |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/addPassword` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.AddRemoveCreds.All (Application) |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Create (Delegated) |  |
| PATCH | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/owners/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/removeKey` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.AddRemoveCreds.All (Application) |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/removePassword` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.AddRemoveCreds.All (Application) |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/unsetVerifiedPublisher` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.DeleteRestore.All (Application) |  |
| GET | `/applications/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Read.All (Application) |  |
| POST | `/applications/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Create (Delegated) |  |
| GET | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprint.Read.All (Application) |  |
| PATCH | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprint.UpdateBranding.All (Application) |  |
| DELETE | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprint.DeleteRestore.All (Application) |  |
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| POST | `/servicePrincipals(appId='{id}')/microsoft.graph.agentIdentityBlueprintPrincipal/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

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
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [federatedIdentityExpression](https://learn.microsoft.com/graph/api/resources/federatedidentityexpression?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [inheritablePermission](https://learn.microsoft.com/graph/api/resources/inheritablepermission?view=graph-rest-1.0)
- [inheritableScopes](https://learn.microsoft.com/graph/api/resources/inheritablescopes?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
