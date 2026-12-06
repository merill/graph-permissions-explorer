# AgentIdentityBlueprintPrincipal.EnableDisable.All

> Allows enabling or disabling agent identity blueprint principals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprintPrincipal.EnableDisable.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Enable or disable agent identity blueprint principals.
- Description: Allows enabling or disabling agent identity blueprint principals without a signed-in user.
- ID: a0bdd23d-8b19-4682-b428-574d96527c6f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Enable or disable agent identity blueprint principals.
- Description: Allows enabling or disabling agent identity blueprint principals on behalf of the signed-in user.
- ID: e7475e0a-9f02-43e2-a250-5c2ea74ccd0e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/servicePrincipals/{id}/graph.agentIdentityBlueprintPrincipal` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
