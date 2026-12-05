# Policy.ReadWrite.ConditionalAccess

> Allows the app to read and write your organization's conditional access policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.ConditionalAccess.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write your organization's conditional access policies
- Description: Allows the app to read and write your organization's conditional access policies, without a signed-in user.
- ID: 01c0a623-fc9b-48e9-b794-0756f8e8f067
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write your organization's conditional access policies
- Description: Allows the app to read and write your organization's conditional access policies on behalf of the signed-in user.
- ID: ad902697-1014-4ef5-81ef-2b4301988e8c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (53)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/conditionalAccess/authenticationContextClassReferences` | v1.0, beta | Application, Delegated |  | AuthenticationContext.Read.All (Application) | Get-MgIdentityConditionalAccessAuthenticationContextClassReference, Get-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| POST | `/identity/conditionalAccess/authenticationContextClassReferences` | beta | Application, Delegated |  | AuthenticationContext.ReadWrite.All (Application) | New-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| PATCH | `/identity/conditionalAccess/authenticationContextClassReferences/{id}` | v1.0, beta | Application, Delegated |  | AuthenticationContext.ReadWrite.All (Application) | Update-MgIdentityConditionalAccessAuthenticationContextClassReference, Update-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalaccess/authenticationstrength/combinations` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| POST | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityConditionalAccessAuthenticationStrengthPolicyCombinationConfiguration |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/conditionalaccess/claimProviders` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| PATCH | `/identity/conditionalaccess/claimProviders/{id}` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| DELETE | `/identity/conditionalaccess/claimProviders/{id}` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| POST | `/identity/conditionalaccess/claimProviders/{id}/validate` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| PATCH | `/identity/conditionalaccess/classicpolicies/{id}` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| POST | `/identity/conditionalAccess/evaluate` | v1.0, beta | Application, Delegated |  | Policy.Read.ConditionalAccess (Application) | Test-MgIdentityConditionalAccess, Test-MgBetaIdentityConditionalAccess |
| POST | `/identity/conditionalAccess/namedLocations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityConditionalAccessNamedLocation, New-MgBetaIdentityConditionalAccessNamedLocation |
| PATCH | `/identity/conditionalAccess/namedLocations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityConditionalAccessNamedLocation, Update-MgBetaIdentityConditionalAccessNamedLocation |
| DELETE | `/identity/conditionalAccess/namedLocations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityConditionalAccessNamedLocation, Remove-MgBetaIdentityConditionalAccessNamedLocation |
| GET | `/identity/conditionalAccess/plans` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/conditionalAccess/plans` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/conditionalAccess/plans/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/conditionalAccess/plans/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/conditionalAccess/plans/{id}/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/conditionalAccess/plans/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/conditionalAccess/plans/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/conditionalAccess/policies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityConditionalAccessPolicy, New-MgBetaIdentityConditionalAccessPolicy |
| PATCH | `/identity/conditionalAccess/policies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityConditionalAccessPolicy, Update-MgBetaIdentityConditionalAccessPolicy |
| DELETE | `/identity/conditionalAccess/policies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityConditionalAccessPolicy, Remove-MgBetaIdentityConditionalAccessPolicy |
| PATCH | `/identity/conditionalAccess/settings` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/conditionalAccess/settings` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/conditionalaccess/vpnconnectivitycertificates` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| PATCH | `/identity/conditionalaccess/vpnconnectivitycertificates/{id}` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| DELETE | `/identity/conditionalaccess/vpnconnectivitycertificates/{id}` | beta | Delegated |  | Policy.Read.All (Delegated) |  |
| PATCH | `/identity/continuousAccessEvaluationPolicy` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityContinuouAccessEvaluationPolicy |
| GET | `/identity/securitydefaults` | beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| GET | `/identity/securitydefaults/rules` | beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| GET | `/identity/securitydefaults/rules/{id}` | beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| GET | `/policies/authenticationStrengthPolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| POST | `/policies/authenticationStrengthPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyAuthenticationStrengthPolicy, New-MgBetaPolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| PATCH | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyAuthenticationStrengthPolicy, Update-MgBetaPolicyAuthenticationStrengthPolicy |
| DELETE | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyAuthenticationStrengthPolicy, Remove-MgBetaPolicyAuthenticationStrengthPolicy |
| POST | `/policies/authenticationStrengthPolicies/{id}/updateAllowedCombinations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyAuthenticationStrengthPolicyAllowedCombination, Update-MgBetaPolicyAuthenticationStrengthPolicyAllowedCombination |
| GET | `/policies/authenticationStrengthPolicies/{id}/usage` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Invoke-MgUsagePolicyAuthenticationStrengthPolicy, Invoke-MgBetaUsagePolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/findByMethodMode(authenticationMethodModes={id})` | beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Find-MgBetaPolicyAuthenticationStrengthPolicyByMethodMode |
| PATCH | `/policies/identitySecurityDefaultsEnforcementPolicy` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Update-MgPolicyIdentitySecurityDefaultEnforcementPolicy, Update-MgBetaPolicyIdentitySecurityDefaultEnforcementPolicy |
| GET | `/tenantRelationships/managedTenants/conditionalAccessPolicyCoverages` | beta | Delegated |  | Policy.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantConditionalAccessPolicyCoverage |
| GET | `/tenantRelationships/managedTenants/conditionalAccessPolicyCoverages/{id}` | beta | Delegated |  | Policy.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantConditionalAccessPolicyCoverage |

## Data it exposes

- [authenticationCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/authenticationcombinationconfiguration?view=graph-rest-1.0)
- [authenticationContextClassReference](https://learn.microsoft.com/graph/api/resources/authenticationcontextclassreference?view=graph-rest-1.0)
- [authenticationMethodModeDetail](https://learn.microsoft.com/graph/api/resources/authenticationmethodmodedetail?view=graph-rest-1.0)
- [authenticationStrengthPolicy](https://learn.microsoft.com/graph/api/resources/authenticationstrengthpolicy?view=graph-rest-1.0)
- [authenticationStrengthUsage](https://learn.microsoft.com/graph/api/resources/authenticationstrengthusage?view=graph-rest-1.0)
- [compliantNetworkNamedLocation](https://learn.microsoft.com/graph/api/resources/compliantnetworknamedlocation?view=graph-rest-1.0)
- [conditionalAccessApplications](https://learn.microsoft.com/graph/api/resources/conditionalaccessapplications?view=graph-rest-1.0)
- [conditionalAccessConditionSet](https://learn.microsoft.com/graph/api/resources/conditionalaccessconditionset?view=graph-rest-1.0)
- [conditionalAccessExclusions](https://learn.microsoft.com/graph/api/resources/conditionalaccessexclusions?view=graph-rest-1.0)
- [conditionalAccessGrantControls](https://learn.microsoft.com/graph/api/resources/conditionalaccessgrantcontrols?view=graph-rest-1.0)
- [conditionalAccessPolicy](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicy?view=graph-rest-1.0)
- [conditionalAccessPolicyPlan](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyplan?view=graph-rest-1.0)
- [conditionalAccessPolicyRule](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyrule?view=graph-rest-1.0)
- [conditionalAccessPolicyRuleControls](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyrulecontrols?view=graph-rest-1.0)
- [conditionalAccessSessionControls](https://learn.microsoft.com/graph/api/resources/conditionalaccesssessioncontrols?view=graph-rest-1.0)
- [conditionalaccesssettings](https://learn.microsoft.com/graph/api/resources/conditionalaccesssettings?view=graph-rest-1.0)
- [conditionalAccessUsers](https://learn.microsoft.com/graph/api/resources/conditionalaccessusers?view=graph-rest-1.0)
- [continuousAccessEvaluationPolicy](https://learn.microsoft.com/graph/api/resources/continuousaccessevaluationpolicy?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [fido2CombinationConfiguration](https://learn.microsoft.com/graph/api/resources/fido2combinationconfiguration?view=graph-rest-1.0)
- [identitySecurityDefaultsEnforcementPolicy](https://learn.microsoft.com/graph/api/resources/identitysecuritydefaultsenforcementpolicy?view=graph-rest-1.0)
- [ipNamedLocation](https://learn.microsoft.com/graph/api/resources/ipnamedlocation?view=graph-rest-1.0)
- [ipRange](https://learn.microsoft.com/graph/api/resources/iprange?view=graph-rest-1.0)
- [conditionalAccessPolicyCoverage](https://learn.microsoft.com/graph/api/resources/managedtenants-conditionalaccesspolicycoverage?view=graph-rest-1.0)
- [namedLocation](https://learn.microsoft.com/graph/api/resources/namedlocation?view=graph-rest-1.0)
- [signInConditions](https://learn.microsoft.com/graph/api/resources/signinconditions?view=graph-rest-1.0)
- [signInContext](https://learn.microsoft.com/graph/api/resources/signincontext?view=graph-rest-1.0)
- [signInIdentity](https://learn.microsoft.com/graph/api/resources/signinidentity?view=graph-rest-1.0)
- [updateAllowedCombinationsResult](https://learn.microsoft.com/graph/api/resources/updateallowedcombinationsresult?view=graph-rest-1.0)
- [whatIfAnalysisResult](https://learn.microsoft.com/graph/api/resources/whatifanalysisresult?view=graph-rest-1.0)
- [x509CertificateCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificatecombinationconfiguration?view=graph-rest-1.0)
