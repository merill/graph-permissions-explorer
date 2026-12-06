# Policy.Read.HybridAuthentication

> 

Source: https://graphpermissions.merill.net/permission/Policy.Read.HybridAuthentication.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/onPremisesPublishingProfiles/{id}/` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfile |
| GET | `/onPremisesPublishingProfiles/{id}/agentGroups` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileAgentGroup |
| GET | `/onpremisespublishingprofiles/{id}/agentgroups/{id}` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileAgentGroup |
| GET | `/onPremisesPublishingProfiles/{id}/agents` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents/{id}` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents/{id}?$expand=agentGroups` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileAgent |
| GET | `/policies/featureRolloutPolicies` | v1.0, beta | Delegated | Delegated |  | Get-MgPolicyFeatureRolloutPolicy, Get-MgBetaPolicyFeatureRolloutPolicy |
| GET | `/policies/hybridAuthenticationPolicy` | beta | Application, Delegated |  | Policy.Read.All (Application) |  |

## Data it exposes

- [featureRolloutPolicy](https://learn.microsoft.com/graph/api/resources/featurerolloutpolicy?view=graph-rest-1.0)
- [onPremisesAgent](https://learn.microsoft.com/graph/api/resources/onpremisesagent?view=graph-rest-1.0)
- [onPremisesAgentGroup](https://learn.microsoft.com/graph/api/resources/onpremisesagentgroup?view=graph-rest-1.0)
- [onPremisesPublishingProfile](https://learn.microsoft.com/graph/api/resources/onpremisespublishingprofile?view=graph-rest-1.0)
