# AgentIdentityBlueprint.Create

> Allows creating new agent identity blueprints on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprint.Create.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Create agent identity blueprints.
- Description: Allows creating new agent identity blueprints without a signed-in user.
- ID: ea4b2453-ad2d-4d94-9155-10d5d9493ce9
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Create agent identity blueprints.
- Description: Allows creating new agent identity blueprints on behalf of the signed-in user.
- ID: 8fc15edd-ba24-494e-9bf6-d38e1b7ba8fd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/applications(appId='{id}')/federatedIdentityCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/federatedIdentityCredentials` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaApplicationFederatedIdentityCredential |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [federatedIdentityExpression](https://learn.microsoft.com/graph/api/resources/federatedidentityexpression?view=graph-rest-1.0)
- [inheritablePermission](https://learn.microsoft.com/graph/api/resources/inheritablepermission?view=graph-rest-1.0)
- [inheritableScopes](https://learn.microsoft.com/graph/api/resources/inheritablescopes?view=graph-rest-1.0)
