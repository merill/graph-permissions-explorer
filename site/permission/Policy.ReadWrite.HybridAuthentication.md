# Policy.ReadWrite.HybridAuthentication

> 

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.HybridAuthentication.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (24)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/onPremisesPublishingProfiles/{id}/` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfile |
| PATCH | `/onpremisespublishingprofiles/{id}/agentgroups` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/{id}/agentGroups` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileAgentGroup |
| GET | `/onpremisespublishingprofiles/{id}/agentgroups/{id}` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileAgentGroup |
| DELETE | `/onpremisespublishingprofiles/{id}/agentgroups/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaOnPremisePublishingProfileAgentGroup |
| POST | `/onpremisespublishingprofiles/{id}/agentgroups/{id}/agents` | beta | Delegated | Delegated |  | New-MgBetaOnPremisePublishingProfileAgentGroupAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents/{id}` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents/{id}?$expand=agentGroups` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgent |
| POST | `/onpremisespublishingprofiles/{id}/agents/{id}/agentgroups` | beta | Delegated | Delegated |  |  |
| DELETE | `/onpremisespublishingprofiles/{id}/agents/{id}/agentgroups/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/onPremisesPublishingProfiles/{id}/agents/{id}/agentGroups/{id}/$ref` | beta | Delegated | Delegated |  |  |
| POST | `/onPremisesPublishingProfiles/{id}/agents/{id}/agentGroups/$ref` | beta | Delegated | Delegated |  |  |
| GET | `/policies/featureRolloutPolicies` | v1.0, beta | Delegated | Delegated |  | Get-MgPolicyFeatureRolloutPolicy, Get-MgBetaPolicyFeatureRolloutPolicy |
| POST | `/policies/featureRolloutPolicies` | v1.0, beta | Delegated | Delegated |  | New-MgPolicyFeatureRolloutPolicy, New-MgBetaPolicyFeatureRolloutPolicy |
| GET | `/policies/featureRolloutPolicies/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPolicyFeatureRolloutPolicy, Get-MgBetaPolicyFeatureRolloutPolicy |
| PATCH | `/policies/featureRolloutPolicies/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgPolicyFeatureRolloutPolicy, Update-MgBetaPolicyFeatureRolloutPolicy |
| DELETE | `/policies/featureRolloutPolicies/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgPolicyFeatureRolloutPolicy, Remove-MgBetaPolicyFeatureRolloutPolicy |
| POST | `/policies/featurerolloutpolicies/{id}/appliesto` | v1.0, beta | Delegated | Delegated |  | New-MgPolicyFeatureRolloutPolicyApplyTo, New-MgBetaPolicyFeatureRolloutPolicyApplyTo |
| DELETE | `/policies/featurerolloutpolicies/{id}/appliesto/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/policies/featureRolloutPolicies/{id}/appliesTo/{id}/$ref` | v1.0, beta | Delegated | Delegated |  | Remove-MgPolicyFeatureRolloutPolicyApplyToDirectoryObjectByRef, Remove-MgBetaPolicyFeatureRolloutPolicyApplyToDirectoryObjectByRef |
| POST | `/policies/featureRolloutPolicies/{id}/appliesTo/$ref` | v1.0, beta | Delegated | Delegated |  | New-MgPolicyFeatureRolloutPolicyApplyToByRef, New-MgBetaPolicyFeatureRolloutPolicyApplyToByRef |
| GET | `/policies/hybridAuthenticationPolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/hybridAuthenticationPolicy` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [featureRolloutPolicy](https://learn.microsoft.com/graph/api/resources/featurerolloutpolicy?view=graph-rest-1.0)
- [onPremisesAgent](https://learn.microsoft.com/graph/api/resources/onpremisesagent?view=graph-rest-1.0)
- [onPremisesAgentGroup](https://learn.microsoft.com/graph/api/resources/onpremisesagentgroup?view=graph-rest-1.0)
- [onPremisesPublishingProfile](https://learn.microsoft.com/graph/api/resources/onpremisespublishingprofile?view=graph-rest-1.0)
