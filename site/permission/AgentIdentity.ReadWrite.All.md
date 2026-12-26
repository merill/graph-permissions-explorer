# AgentIdentity.ReadWrite.All

> Allows the client to read, update, create, and delete agent identities on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentity.ReadWrite.All.html
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read and write all agent identities
- Description: Allows the client to read, update, create, and delete agent identities without a signed-in user.
- ID: dcf7150a-88d4-4fe6-9be1-c2744c455397
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all agent identities
- Description: Allows the client to read, update, create, and delete agent identities on behalf of the signed-in user.
- ID: 4a4facd5-0ee1-49b7-a5b2-fdcc2491685e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (17)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| PATCH | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| PATCH | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) | Update-MgServicePrincipal, Update-MgBetaServicePrincipal |
| PATCH | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated |  | AgentIdentity.CreateAsManager (Application), AgentIdentity.EnableDisable.All (Delegated) |  |
| POST | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/microsoft.graph.identityGovernance.attest` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/owners/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/sponsors` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/sponsors/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/sponsors/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals/{id}/microsoft.graph.identityGovernance.attest` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated |  | AgentIdentity.Read.All (Application) |  |
| POST | `/servicePrincipals/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated |  | AgentIdentity.Create.All (Delegated) |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}` | beta | Application, Delegated |  | AgentIdentity.Read.All (Application) |  |
| PATCH | `/servicePrincipals/microsoft.graph.agentIdentity/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/servicePrincipals/microsoft.graph.agentIdentity/{id}` | beta | Application, Delegated |  |  |  |
| POST | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/microsoft.graph.identityGovernance.extend` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [addIn](https://learn.microsoft.com/graph/api/resources/addin?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRole](https://learn.microsoft.com/graph/api/resources/approle?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [lifecyclePolicy](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicy?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [samlSingleSignOnSettings](https://learn.microsoft.com/graph/api/resources/samlsinglesignonsettings?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
