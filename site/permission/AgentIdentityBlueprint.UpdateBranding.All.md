# AgentIdentityBlueprint.UpdateBranding.All

> Allows updating agent identity blueprint branding on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprint.UpdateBranding.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Update agent identity blueprint branding
- Description: Allows updating agent identity blueprint branding without a signed-in user.
- ID: 76232daa-a1e4-4544-b664-495a006513bf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Update agent identity blueprint branding
- Description: Allows updating agent identity blueprint branding on behalf of the signed-in user.
- ID: 60960e31-67cb-4d25-9d36-4922109923a2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [federatedIdentityExpression](https://learn.microsoft.com/graph/api/resources/federatedidentityexpression?view=graph-rest-1.0)
