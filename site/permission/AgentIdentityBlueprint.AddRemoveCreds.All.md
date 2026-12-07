# AgentIdentityBlueprint.AddRemoveCreds.All

> Allows updating agent identity blueprint credentials on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprint.AddRemoveCreds.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Update agent identity blueprint credentials
- Description: Allows updating agent identity blueprint credentials without a signed-in user.
- ID: 0510736e-bdfb-4b37-9a1f-89b4a074763a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Update agent identity blueprint credentials
- Description: Allows updating agent identity blueprint credentials on behalf of the signed-in user.
- ID: 75b5feb2-bfe7-423f-907d-cc505186f246
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/addKey` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/addPassword` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/removeKey` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/removePassword` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprint.UpdateBranding.All (Application) |  |

## Data it exposes

- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [federatedIdentityExpression](https://learn.microsoft.com/graph/api/resources/federatedidentityexpression?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
