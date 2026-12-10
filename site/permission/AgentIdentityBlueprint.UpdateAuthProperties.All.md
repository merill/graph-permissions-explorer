# AgentIdentityBlueprint.UpdateAuthProperties.All

> Allows updating agent identity blueprint authorization and authentication properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdentityBlueprint.UpdateAuthProperties.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Update agent identity blueprint authorization and authentication properties
- Description: Allows updating agent identity blueprint authorization and authentication properties without a signed-in user.
- ID: 19202363-278e-49c2-bf00-391e2ba00881
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Update agent identity blueprint authorization and authentication properties
- Description: Allows updating agent identity blueprint authorization and authentication properties on behalf of the signed-in user.
- ID: 6f677aa9-25af-49a5-8a1d-628dc7f0d009
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/applications/microsoft.graph.agentIdentityBlueprint/{id}` | beta | Application, Delegated |  | AgentIdentityBlueprint.UpdateBranding.All (Application) |  |
