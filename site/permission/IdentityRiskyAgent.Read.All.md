# IdentityRiskyAgent.Read.All

> Allows the app to read risky agents information in your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityRiskyAgent.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all risky agents information
- Description: Allows the app to read the risky agents information in your organization without a signed-in user.
- ID: 4aadfb66-d49a-414a-a883-d8c240b6fa33
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read risky agents information
- Description: Allows the app to read risky agents information in your organization, on behalf of the signed-in user.
- ID: 3215c57f-3faa-4295-95c2-6f14a5bc6124
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityProtection/riskyAgents` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRiskyAgent |
| GET | `/identityProtection/riskyAgents/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRiskyAgent |
| GET | `/identityprotection/riskyagents/summary` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [riskyAgent](https://learn.microsoft.com/graph/api/resources/riskyagent?view=graph-rest-1.0)
- [riskyAgentIdentity](https://learn.microsoft.com/graph/api/resources/riskyagentidentity?view=graph-rest-1.0)
- [riskyAgentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/riskyagentidentityblueprintprincipal?view=graph-rest-1.0)
- [riskyAgentUser](https://learn.microsoft.com/graph/api/resources/riskyagentuser?view=graph-rest-1.0)
