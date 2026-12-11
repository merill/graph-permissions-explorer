# AgentIdentityBlueprintPrincipal.Create

> Allows creating new agent identity blueprint principals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprintPrincipal.Create.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Create agent identity blueprint principals.
- Description: Allows creating new agent identity blueprint principals without a signed-in user.
- ID: 8959696d-d07e-4916-9b1e-3ba9ce459161
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Create agent identity blueprint principals.
- Description: Allows creating new agent identity blueprint principals on behalf of the signed-in user.
- ID: 00dcd896-6b23-42ce-b5de-c58493c05e22
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/servicePrincipals/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
