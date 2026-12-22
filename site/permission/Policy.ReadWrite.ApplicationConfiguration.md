# Policy.ReadWrite.ApplicationConfiguration

> Allows the app to read and write your organization's application configuration policies on behalf of the signed-in user.  This includes policies such as activityBasedTimeoutPolicy, claimsMappingPolicy, homeRealmDiscoveryPolicy,  tokenIssuancePolicy and tokenLifetimePolicy.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.ApplicationConfiguration.html
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read and write your organization's application configuration policies
- Description: Allows the app to read and write your organization's application configuration policies, without a signed-in user.  This includes policies such as activityBasedTimeoutPolicy, claimsMappingPolicy, homeRealmDiscoveryPolicy, tokenIssuancePolicy  and tokenLifetimePolicy.
- ID: be74164b-cff1-491c-8741-e671cb536e13
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's application configuration policies
- Description: Allows the app to read and write your organization's application configuration policies on behalf of the signed-in user.  This includes policies such as activityBasedTimeoutPolicy, claimsMappingPolicy, homeRealmDiscoveryPolicy,  tokenIssuancePolicy and tokenLifetimePolicy.
- ID: b27add92-efb2-4f16-84f5-8108ba77985c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (103)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications(appId='{id}')/tokenIssuancePolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/tokenIssuancePolicies/{id}/$ref` | v1.0 | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/tokenIssuancePolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| GET | `/applications(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `/applications(appid={id})/tokenissuancepolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appid={id})/tokenlifetimepolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications/{id}/appmanagementpolicies` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/applications/{id}/appmanagementpolicies` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/applications/{id}/appManagementPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgApplicationAppManagementPolicyAppManagementPolicyByRef, Remove-MgBetaApplicationAppManagementPolicyAppManagementPolicyByRef |
| POST | `/applications/{id}/appManagementPolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgApplicationAppManagementPolicyByRef, New-MgBetaApplicationAppManagementPolicyByRef |
| POST | `/applications/{id}/tokenissuancepolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}/tokenIssuancePolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgApplicationTokenIssuancePolicy, Get-MgBetaApplicationTokenIssuancePolicy |
| DELETE | `/applications/{id}/tokenissuancepolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/tokenIssuancePolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Remove-MgApplicationTokenIssuancePolicyTokenIssuancePolicyByRef, Remove-MgBetaApplicationTokenIssuancePolicyTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenIssuancePolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | New-MgApplicationTokenIssuancePolicyByRef, New-MgBetaApplicationTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenlifetimepolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}/tokenLifetimePolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgApplicationTokenLifetimePolicy, Get-MgBetaApplicationTokenLifetimePolicy |
| DELETE | `/applications/{id}/tokenlifetimepolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Remove-MgApplicationTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaApplicationTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/applications/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | New-MgApplicationTokenLifetimePolicyByRef, New-MgBetaApplicationTokenLifetimePolicyByRef |
| GET | `/identity/events/onSignupStart` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/events/onSignupStart` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/events/onSignupStart/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/identity/events/onSignupStart/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/events/onSignupStart/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/events/onSignupStart/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/activityBasedTimeoutPolicies` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgPolicyActivityBasedTimeoutPolicy |
| POST | `/policies/activityBasedTimeoutPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyActivityBasedTimeoutPolicy, New-MgBetaPolicyActivityBasedTimeoutPolicy |
| GET | `/policies/activityBasedTimeoutPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyActivityBasedTimeoutPolicy, Get-MgBetaPolicyActivityBasedTimeoutPolicy |
| PATCH | `/policies/activityBasedTimeoutPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyActivityBasedTimeoutPolicy, Update-MgBetaPolicyActivityBasedTimeoutPolicy |
| DELETE | `/policies/activityBasedTimeoutPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyActivityBasedTimeoutPolicy, Remove-MgBetaPolicyActivityBasedTimeoutPolicy |
| GET | `/policies/appManagementPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAppManagementPolicy, Get-MgBetaPolicyAppManagementPolicy |
| POST | `/policies/appManagementPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyAppManagementPolicy, New-MgBetaPolicyAppManagementPolicy |
| GET | `/policies/appManagementPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAppManagementPolicy, Get-MgBetaPolicyAppManagementPolicy |
| PATCH | `/policies/appManagementPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyAppManagementPolicy, Update-MgBetaPolicyAppManagementPolicy |
| DELETE | `/policies/appManagementPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyAppManagementPolicy, Remove-MgBetaPolicyAppManagementPolicy |
| GET | `/policies/appManagementPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyAppManagementPolicyApplyTo, Get-MgBetaPolicyAppManagementPolicyApplyTo |
| GET | `/policies/claimsMappingPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyClaimMappingPolicy, Get-MgBetaPolicyClaimMappingPolicy |
| POST | `/policies/claimsMappingPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyClaimMappingPolicy, New-MgBetaPolicyClaimMappingPolicy |
| GET | `/policies/claimsMappingPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyClaimMappingPolicy, Get-MgBetaPolicyClaimMappingPolicy |
| PATCH | `/policies/claimsMappingPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyClaimMappingPolicy, Update-MgBetaPolicyClaimMappingPolicy |
| DELETE | `/policies/claimsMappingPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyClaimMappingPolicy, Remove-MgBetaPolicyClaimMappingPolicy |
| GET | `/policies/claimsMappingPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyClaimMappingPolicyApplyTo, Get-MgBetaPolicyClaimMappingPolicyApplyTo |
| GET | `/policies/defaultAppManagementPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyDefaultAppManagementPolicy, Get-MgBetaPolicyDefaultAppManagementPolicy |
| PATCH | `/policies/defaultAppManagementPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyDefaultAppManagementPolicy, Update-MgBetaPolicyDefaultAppManagementPolicy |
| GET | `/policies/homeRealmDiscoveryPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyHomeRealmDiscoveryPolicy, Get-MgBetaPolicyHomeRealmDiscoveryPolicy |
| POST | `/policies/homeRealmDiscoveryPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyHomeRealmDiscoveryPolicy, New-MgBetaPolicyHomeRealmDiscoveryPolicy |
| GET | `/policies/homeRealmDiscoveryPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyHomeRealmDiscoveryPolicy, Get-MgBetaPolicyHomeRealmDiscoveryPolicy |
| PATCH | `/policies/homeRealmDiscoveryPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyHomeRealmDiscoveryPolicy, Update-MgBetaPolicyHomeRealmDiscoveryPolicy |
| DELETE | `/policies/homeRealmDiscoveryPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyHomeRealmDiscoveryPolicy, Remove-MgBetaPolicyHomeRealmDiscoveryPolicy |
| GET | `/policies/homeRealmDiscoveryPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyHomeRealmDiscoveryPolicyApplyTo, Get-MgBetaPolicyHomeRealmDiscoveryPolicyApplyTo |
| GET | `/policies/tokenissuancepolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenIssuancePolicy, Get-MgBetaPolicyTokenIssuancePolicy |
| POST | `/policies/tokenissuancepolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyTokenIssuancePolicy, New-MgBetaPolicyTokenIssuancePolicy |
| GET | `/policies/tokenIssuancePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenIssuancePolicy, Get-MgBetaPolicyTokenIssuancePolicy |
| PATCH | `/policies/tokenIssuancePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyTokenIssuancePolicy, Update-MgBetaPolicyTokenIssuancePolicy |
| DELETE | `/policies/tokenIssuancePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyTokenIssuancePolicy, Remove-MgBetaPolicyTokenIssuancePolicy |
| GET | `/policies/tokenIssuancePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyTokenIssuancePolicyApplyTo, Get-MgBetaPolicyTokenIssuancePolicyApplyTo |
| POST | `/policies/tokenlifetimepolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyTokenLifetimePolicy, New-MgBetaPolicyTokenLifetimePolicy |
| GET | `/policies/tokenLifetimePolicies` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenLifetimePolicy |
| GET | `/policies/tokenLifetimePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenLifetimePolicy, Get-MgBetaPolicyTokenLifetimePolicy |
| PATCH | `/policies/tokenLifetimePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyTokenLifetimePolicy, Update-MgBetaPolicyTokenLifetimePolicy |
| DELETE | `/policies/tokenLifetimePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyTokenLifetimePolicy, Remove-MgBetaPolicyTokenLifetimePolicy |
| GET | `/policies/tokenLifetimePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyTokenLifetimePolicyApplyTo, Get-MgBetaPolicyTokenLifetimePolicyApplyTo |
| GET | `/servicePrincipals(appId='{id}')/claimsMappingPolicies` | v1.0 | Application, Delegated |  | Policy.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies` | v1.0 | Application, Delegated |  | Policy.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `/serviceprincipals(appid={id})/claimsmappingpolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/claimsmappingpolicies/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/tokenlifetimepolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/appManagementPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/serviceprincipals/{id}/claimsmappingpolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/claimsMappingPolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgServicePrincipalClaimMappingPolicy, Get-MgBetaServicePrincipalClaimMappingPolicy |
| DELETE | `/serviceprincipals/{id}/claimsmappingpolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Remove-MgServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef, Remove-MgBetaServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef |
| POST | `/servicePrincipals/{id}/claimsMappingPolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | New-MgServicePrincipalClaimMappingPolicyByRef, New-MgBetaServicePrincipalClaimMappingPolicyByRef |
| GET | `/servicePrincipals/{id}/claimsPolicy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalClaimPolicy |
| PUT | `/servicePrincipals/{id}/claimsPolicy` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaServicePrincipalClaimPolicy |
| PATCH | `/servicePrincipals/{id}/claimsPolicy` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaServicePrincipalClaimPolicy |
| POST | `/serviceprincipals/{id}/homerealmdiscoverypolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgServicePrincipalHomeRealmDiscoveryPolicy, Get-MgBetaServicePrincipalHomeRealmDiscoveryPolicy |
| DELETE | `/serviceprincipals/{id}/homerealmdiscoverypolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Remove-MgServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef, Remove-MgBetaServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef |
| POST | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | New-MgServicePrincipalHomeRealmDiscoveryPolicyByRef, New-MgBetaServicePrincipalHomeRealmDiscoveryPolicyByRef |
| POST | `/serviceprincipals/{id}/tokenlifetimepolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/tokenLifetimePolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgServicePrincipalTokenLifetimePolicy, Get-MgBetaServicePrincipalTokenLifetimePolicy |
| DELETE | `/serviceprincipals/{id}/tokenlifetimepolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Remove-MgServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/servicePrincipals/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | New-MgServicePrincipalTokenLifetimePolicyByRef, New-MgBetaServicePrincipalTokenLifetimePolicyByRef |
| GET | `policies/activityBasedTimeoutPolicies` | beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| GET | `policies/tokenIssuancePolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `policies/tokenIssuancePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `policies/tokenLifetimePolicies` | beta | Application, Delegated |  | Policy.Read.All (Application) |  |
| POST | `policies/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [activityBasedTimeoutPolicy](https://learn.microsoft.com/graph/api/resources/activitybasedtimeoutpolicy?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appManagementApplicationConfiguration](https://learn.microsoft.com/graph/api/resources/appmanagementapplicationconfiguration?view=graph-rest-1.0)
- [appManagementConfiguration](https://learn.microsoft.com/graph/api/resources/appmanagementconfiguration?view=graph-rest-1.0)
- [appManagementServicePrincipalConfiguration](https://learn.microsoft.com/graph/api/resources/appmanagementserviceprincipalconfiguration?view=graph-rest-1.0)
- [authenticationListener](https://learn.microsoft.com/graph/api/resources/authenticationlistener?view=graph-rest-1.0)
- [authenticationSourceFilter](https://learn.microsoft.com/graph/api/resources/authenticationsourcefilter?view=graph-rest-1.0)
- [b2xIdentityUserFlow](https://learn.microsoft.com/graph/api/resources/b2xidentityuserflow?view=graph-rest-1.0)
- [claimsMappingPolicy](https://learn.microsoft.com/graph/api/resources/claimsmappingpolicy?view=graph-rest-1.0)
- [customAppManagementConfiguration](https://learn.microsoft.com/graph/api/resources/customappmanagementconfiguration?view=graph-rest-1.0)
- [customClaimBase](https://learn.microsoft.com/graph/api/resources/customclaimbase?view=graph-rest-1.0)
- [customClaimsPolicy](https://learn.microsoft.com/graph/api/resources/customclaimspolicy?view=graph-rest-1.0)
- [homeRealmDiscoveryPolicy](https://learn.microsoft.com/graph/api/resources/homerealmdiscoverypolicy?view=graph-rest-1.0)
- [invokeUserFlowListener](https://learn.microsoft.com/graph/api/resources/invokeuserflowlistener?view=graph-rest-1.0)
- [policyBase](https://learn.microsoft.com/graph/api/resources/policybase?view=graph-rest-1.0)
- [redirectUriConfiguration](https://learn.microsoft.com/graph/api/resources/redirecturiconfiguration?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [servicePrincipalCredentialConfiguration](https://learn.microsoft.com/graph/api/resources/serviceprincipalcredentialconfiguration?view=graph-rest-1.0)
- [tenantAppManagementPolicy](https://learn.microsoft.com/graph/api/resources/tenantappmanagementpolicy?view=graph-rest-1.0)
- [tokenIssuancePolicy](https://learn.microsoft.com/graph/api/resources/tokenissuancepolicy?view=graph-rest-1.0)
- [tokenLifetimePolicy](https://learn.microsoft.com/graph/api/resources/tokenlifetimepolicy?view=graph-rest-1.0)
