# IdentityRiskyAgent.ReadWrite.All

> Allows the app to read and update identity risky agents information for all agents in your organization on behalf of the signed-in user. Update operations include dismissing risky agents.

Source: https://graphpermissions.merill.net/permission/IdentityRiskyAgent.ReadWrite.All.html
Last changed: 2026-12-16 (4 APIs added)
Data checked: 2026-12-23

## Permission types

### Application

- Display name: Read and write risky agents information
- Description: Allows the app to read and update risky agents information in your organization without a signed-in user.
- ID: dca4e4fd-a7cf-4e6f-86d1-d1ec094d766e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write risky agents information
- Description: Allows the app to read and update identity risky agents information for all agents in your organization on behalf of the signed-in user. Update operations include dismissing risky agents.
- ID: d343bdeb-db6a-4e06-97da-9dafc2d61c60
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityprotection/bulkoperations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityprotection/bulkoperations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityprotection/bulkoperations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityprotection/riskyagents/bulkdismiss` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityProtection/riskyAgents/confirmCompromised` | beta | Application, Delegated | Application, Delegated |  | Confirm-MgBetaRiskyAgentCompromised |
| POST | `/identityProtection/riskyAgents/confirmSafe` | beta | Application, Delegated | Application, Delegated |  | Confirm-MgBetaRiskyAgentSafe |
| POST | `/identityProtection/riskyAgents/dismiss` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaDismissRiskyAgent |
| GET | `/identityprotection/riskyagents/summary` | beta | Application, Delegated |  | IdentityRiskyAgent.Read.All (Application) |  |

## Data it exposes

- [riskyAgent](https://learn.microsoft.com/graph/api/resources/riskyagent?view=graph-rest-1.0)
- [riskyAgentIdentity](https://learn.microsoft.com/graph/api/resources/riskyagentidentity?view=graph-rest-1.0)
- [riskyAgentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/riskyagentidentityblueprintprincipal?view=graph-rest-1.0)
- [riskyAgentUser](https://learn.microsoft.com/graph/api/resources/riskyagentuser?view=graph-rest-1.0)
