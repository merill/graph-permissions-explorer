# AgentIdentity.EnableDisable.All

> Allows the client to enable or disable agent identities on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentity.EnableDisable.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Enable or disable agent identities
- Description: Allows the client to enable or disable agent identities without a signed-in user.
- ID: 69ee0943-4fa4-4ec8-8e52-d12e4ea661a3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Enable or disable agent identities
- Description: Allows the client to enable or disable agent identities on behalf of the signed-in user.
- ID: a501206a-e364-4a3f-be6e-765806d0e323
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/servicePrincipals/microsoft.graph.agentIdentity/{id}` | beta | Application, Delegated |  |  |  |

## Data it exposes

- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
