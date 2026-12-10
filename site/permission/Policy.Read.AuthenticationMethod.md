# Policy.Read.AuthenticationMethod

> Allows the app to read the authentication method policies, on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/Policy.Read.AuthenticationMethod.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read authentication method policies
- Description: Allows the app to read all authentication method policies for the tenant, without a signed-in user. 
- ID: 8e3bc81b-d2f3-4b7b-838c-32c88218d2f0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read authentication method policies
- Description: Allows the app to read the authentication method policies, on behalf of the signed-in user. 
- ID: a6ff13ac-1851-4993-8ca9-a671d70de2d5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (25)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalaccess/authenticationstrength/combinations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthenticationMethodPolicy, Get-MgBetaPolicyAuthenticationMethodPolicy |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration, Get-MgBetaPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/email` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/federatedIdentityCredential` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/fido2` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/hardwareOath` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/microsoftAuthenticator` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Password` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/qrCodePin` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/sms` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/softwareOath` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/temporaryAccessPass` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/VerifiableCredentials` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/VerifiableCredentials/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/voice` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/x509Certificate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationStrengthPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/{id}/usage` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUsagePolicyAuthenticationStrengthPolicy, Invoke-MgBetaUsagePolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/findByMethodMode(authenticationMethodModes={id})` | beta | Application, Delegated | Application, Delegated |  | Find-MgBetaPolicyAuthenticationStrengthPolicyByMethodMode |

## Data it exposes

- [authenticationCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/authenticationcombinationconfiguration?view=graph-rest-1.0)
- [authenticationMethodModeDetail](https://learn.microsoft.com/graph/api/resources/authenticationmethodmodedetail?view=graph-rest-1.0)
- [authenticationmethodspolicies-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethodspolicies-overview?view=graph-rest-1.0)
- [authenticationMethodsPolicy](https://learn.microsoft.com/graph/api/resources/authenticationmethodspolicy?view=graph-rest-1.0)
- [authenticationStrengthPolicy](https://learn.microsoft.com/graph/api/resources/authenticationstrengthpolicy?view=graph-rest-1.0)
- [authenticationStrengthUsage](https://learn.microsoft.com/graph/api/resources/authenticationstrengthusage?view=graph-rest-1.0)
- [emailAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethodconfiguration?view=graph-rest-1.0)
- [externalAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethodconfiguration?view=graph-rest-1.0)
- [fido2AuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethodconfiguration?view=graph-rest-1.0)
- [fido2CombinationConfiguration](https://learn.microsoft.com/graph/api/resources/fido2combinationconfiguration?view=graph-rest-1.0)
- [hardwareOathAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/hardwareoathauthenticationmethodconfiguration?view=graph-rest-1.0)
- [microsoftAuthenticatorAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/microsoftauthenticatorauthenticationmethodconfiguration?view=graph-rest-1.0)
- [passwordAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/passwordauthenticationmethodconfiguration?view=graph-rest-1.0)
- [qrCodePinAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/qrcodepinauthenticationmethodconfiguration?view=graph-rest-1.0)
- [smsAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/smsauthenticationmethodconfiguration?view=graph-rest-1.0)
- [softwareOathAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethodconfiguration?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
- [verifiableCredentialsAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/verifiablecredentialsauthenticationmethodconfiguration?view=graph-rest-1.0)
- [voiceAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/voiceauthenticationmethodconfiguration?view=graph-rest-1.0)
- [x509CertificateAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificateauthenticationmethodconfiguration?view=graph-rest-1.0)
- [x509CertificateCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificatecombinationconfiguration?view=graph-rest-1.0)
