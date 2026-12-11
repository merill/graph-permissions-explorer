# AgentIdentity.Create.All

> Allows the client to create agent identities on behalf of the signed-in user, even if the client is not the parent agent identity blueprint.

Source: https://graphpermissions.merill.net/permission/AgentIdentity.Create.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Create agent identities without an agent blueprint parent
- Description: Allows the client to create agent identities without a signed-in user, even if the client is not the parent agent identity blueprint.
- ID: ad25cc1d-84d8-47df-a08e-b34c2e800819
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Create agent identities without an agent blueprint parent
- Description: Allows the client to create agent identities on behalf of the signed-in user, even if the client is not the parent agent identity blueprint.
- ID: e75eeac6-d759-4ba3-ae5c-773a27efafba
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/servicePrincipals/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
