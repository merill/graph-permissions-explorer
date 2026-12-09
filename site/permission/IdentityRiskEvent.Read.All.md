# IdentityRiskEvent.Read.All

> Allows the app to read identity risk event information for all users in your organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityRiskEvent.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all identity risk event information
- Description: Allows the app to read the identity risk event information for your organization without a signed in user.
- ID: 6e472fd1-ad78-48da-a0f0-97ab2c6b769e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity risk event information
- Description: Allows the app to read identity risk event information for all users in your organization on behalf of the signed-in user.
- ID: 8f6a01e7-0391-4ee5-aa22-a3af122cef27
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityProtection/agentRiskDetections` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAgentRiskDetection |
| GET | `/identityProtection/agentRiskDetections/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAgentRiskDetection |
| GET | `/identityProtection/riskDetections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRiskDetection, Get-MgBetaRiskDetection |
| GET | `/identityProtection/riskDetections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRiskDetection, Get-MgRiskDetection |
| GET | `/identityProtection/servicePrincipalRiskDetections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRiskDetection, Get-MgBetaServicePrincipalRiskDetection |
| GET | `/identityProtection/servicePrincipalRiskDetections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRiskDetection, Get-MgBetaServicePrincipalRiskDetection |
| GET | `/identityProtection/settings/agentNotifications` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/riskDetections` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/riskDetections/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentRiskDetection](https://learn.microsoft.com/graph/api/resources/agentriskdetection?view=graph-rest-1.0)
- [riskDetection](https://learn.microsoft.com/graph/api/resources/riskdetection?view=graph-rest-1.0)
- [servicePrincipalRiskDetection](https://learn.microsoft.com/graph/api/resources/serviceprincipalriskdetection?view=graph-rest-1.0)
