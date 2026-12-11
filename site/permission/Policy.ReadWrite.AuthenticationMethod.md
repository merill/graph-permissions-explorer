# Policy.ReadWrite.AuthenticationMethod

> Allows the app to read and write the authentication method policies, on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.AuthenticationMethod.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all authentication method policies 
- Description: Allows the app to read and write all authentication method policies for the tenant, without a signed-in user. 
- ID: 29c18626-4985-4dcd-85c0-193eef327366
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write authentication method policies
- Description: Allows the app to read and write the authentication method policies, on behalf of the signed-in user. 
- ID: 7e823077-d88e-468f-a337-e18f1f0e6c7c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (77)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/authenticationMethodDevices/hardwareOathDevices` | beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| POST | `/directory/authenticationMethodDevices/hardwareOathDevices` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| PATCH | `/directory/authenticationMethodDevices/hardwareOathDevices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/authenticationMethodDevices/hardwareOathDevices/{id}` | beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| PATCH | `/directory/authenticationMethodDevices/hardwareOathDevices/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| DELETE | `/directory/authenticationMethodDevices/hardwareOathDevices/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalaccess/authenticationstrength/combinations` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| POST | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConditionalAccess (Application) | New-MgIdentityConditionalAccessAuthenticationStrengthPolicyCombinationConfiguration |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConditionalAccess (Application) |  |
| DELETE | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConditionalAccess (Application) |  |
| GET | `/me/authentication/requirements` | beta | Delegated |  | Policy.Read.All (Delegated) | Get-MgBetaUserAuthenticationRequirement |
| PATCH | `/me/authentication/requirements` | beta | Delegated | Delegated |  | Update-MgBetaUserAuthenticationRequirement |
| GET | `/policies/authenticationMethodsPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthenticationMethodPolicy, Get-MgBetaPolicyAuthenticationMethodPolicy |
| PATCH | `/policies/authenticationMethodsPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyAuthenticationMethodPolicy, Update-MgBetaPolicyAuthenticationMethodPolicy |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration, Get-MgBetaPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration, Update-MgBetaPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration, Remove-MgBetaPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/email` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/email` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/email` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/federatedIdentityCredential` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/federatedIdentityCredential` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/federatedIdentityCredential` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/fido2` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/fido2` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/fido2` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/hardwareOath` | beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/hardwareOath` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/hardwareOath` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/microsoftAuthenticator` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/microsoftAuthenticator` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/microsoftAuthenticator` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/password` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Password` | beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Password` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/passwordlessmicrosoftauthenticator` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/passwordlessmicrosoftauthenticator` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/passwordlessmicrosoftauthenticator` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/qrCodePin` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/qrCodePin` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/qrCodePin` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/sms` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/sms` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/sms` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/softwareOath` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/softwareOath` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/softwareOath` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/temporaryAccessPass` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/temporaryAccessPass` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/TemporaryAccessPass` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/VerifiableCredentials` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/VerifiableCredentials` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/VerifiableCredentials` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/VerifiableCredentials/{id}` | beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/voice` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/voice` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/voice` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/x509Certificate` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| PATCH | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/x509Certificate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/x509Certificate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/authenticationStrengthPolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| POST | `/policies/authenticationStrengthPolicies` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConditionalAccess (Application) | New-MgPolicyAuthenticationStrengthPolicy, New-MgBetaPolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| PATCH | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConditionalAccess (Application) | Update-MgPolicyAuthenticationStrengthPolicy, Update-MgBetaPolicyAuthenticationStrengthPolicy |
| DELETE | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConditionalAccess (Application) | Remove-MgPolicyAuthenticationStrengthPolicy, Remove-MgBetaPolicyAuthenticationStrengthPolicy |
| POST | `/policies/authenticationStrengthPolicies/{id}/updateAllowedCombinations` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConditionalAccess (Application) | Update-MgPolicyAuthenticationStrengthPolicyAllowedCombination, Update-MgBetaPolicyAuthenticationStrengthPolicyAllowedCombination |
| GET | `/policies/authenticationStrengthPolicies/{id}/usage` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Invoke-MgUsagePolicyAuthenticationStrengthPolicy, Invoke-MgBetaUsagePolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/findByMethodMode(authenticationMethodModes={id})` | beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Find-MgBetaPolicyAuthenticationStrengthPolicyByMethodMode |
| PATCH | `/policies/b2cAuthenticationMethodsPolicy` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaPolicyB2CAuthenticationMethodPolicy |
| GET | `/users/{id}/authentication/requirements` | beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgBetaUserAuthenticationRequirement |
| PATCH | `/users/{id}/authentication/requirements` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserAuthenticationRequirement |
| GET | `/users/{id}/authentication/signInPreferences` | beta | Application, Delegated |  | Policy.Read.All (Application), UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationSignInPreference |
| PATCH | `/users/{id}/authentication/signInPreferences` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserAuthenticationSignInPreference |

## Data it exposes

- [authenticationCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/authenticationcombinationconfiguration?view=graph-rest-1.0)
- [authenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/authenticationmethodconfiguration?view=graph-rest-1.0)
- [authenticationMethodModeDetail](https://learn.microsoft.com/graph/api/resources/authenticationmethodmodedetail?view=graph-rest-1.0)
- [authenticationmethodspolicies-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethodspolicies-overview?view=graph-rest-1.0)
- [authenticationMethodsPolicy](https://learn.microsoft.com/graph/api/resources/authenticationmethodspolicy?view=graph-rest-1.0)
- [authenticationStrengthPolicy](https://learn.microsoft.com/graph/api/resources/authenticationstrengthpolicy?view=graph-rest-1.0)
- [authenticationStrengthUsage](https://learn.microsoft.com/graph/api/resources/authenticationstrengthusage?view=graph-rest-1.0)
- [b2cAuthenticationMethodsPolicy](https://learn.microsoft.com/graph/api/resources/b2cauthenticationmethodspolicy?view=graph-rest-1.0)
- [emailAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethodconfiguration?view=graph-rest-1.0)
- [excludeTarget](https://learn.microsoft.com/graph/api/resources/excludetarget?view=graph-rest-1.0)
- [externalAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethodconfiguration?view=graph-rest-1.0)
- [fido2AuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethodconfiguration?view=graph-rest-1.0)
- [fido2CombinationConfiguration](https://learn.microsoft.com/graph/api/resources/fido2combinationconfiguration?view=graph-rest-1.0)
- [hardwareOathAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/hardwareoathauthenticationmethodconfiguration?view=graph-rest-1.0)
- [hardwareOathTokenAuthenticationMethodDevice](https://learn.microsoft.com/graph/api/resources/hardwareoathtokenauthenticationmethoddevice?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [identityVerificationEventsConfiguration](https://learn.microsoft.com/graph/api/resources/identityverificationeventsconfiguration?view=graph-rest-1.0)
- [microsoftAuthenticatorAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/microsoftauthenticatorauthenticationmethodconfiguration?view=graph-rest-1.0)
- [openIdConnectSetting](https://learn.microsoft.com/graph/api/resources/openidconnectsetting?view=graph-rest-1.0)
- [passwordAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/passwordauthenticationmethodconfiguration?view=graph-rest-1.0)
- [qrCodePinAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/qrcodepinauthenticationmethodconfiguration?view=graph-rest-1.0)
- [registrationEnforcement](https://learn.microsoft.com/graph/api/resources/registrationenforcement?view=graph-rest-1.0)
- [reportSuspiciousActivitySettings](https://learn.microsoft.com/graph/api/resources/reportsuspiciousactivitysettings?view=graph-rest-1.0)
- [smsAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/smsauthenticationmethodconfiguration?view=graph-rest-1.0)
- [softwareOathAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethodconfiguration?view=graph-rest-1.0)
- [strongAuthenticationRequirements](https://learn.microsoft.com/graph/api/resources/strongauthenticationrequirements?view=graph-rest-1.0)
- [systemCredentialPreferences](https://learn.microsoft.com/graph/api/resources/systemcredentialpreferences?view=graph-rest-1.0)
- [telecomProviderSettings](https://learn.microsoft.com/graph/api/resources/telecomprovidersettings?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
- [updateAllowedCombinationsResult](https://learn.microsoft.com/graph/api/resources/updateallowedcombinationsresult?view=graph-rest-1.0)
- [verifiableCredentialsAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/verifiablecredentialsauthenticationmethodconfiguration?view=graph-rest-1.0)
- [voiceAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/voiceauthenticationmethodconfiguration?view=graph-rest-1.0)
- [x509CertificateAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificateauthenticationmethodconfiguration?view=graph-rest-1.0)
- [x509CertificateAuthenticationModeConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificateauthenticationmodeconfiguration?view=graph-rest-1.0)
- [x509CertificateAuthorityScope](https://learn.microsoft.com/graph/api/resources/x509certificateauthorityscope?view=graph-rest-1.0)
- [x509CertificateCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificatecombinationconfiguration?view=graph-rest-1.0)
- [x509CertificateCRLValidationConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificatecrlvalidationconfiguration?view=graph-rest-1.0)
- [x509CertificateIssuerHintsConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificateissuerhintsconfiguration?view=graph-rest-1.0)
- [x509CertificateUserBinding](https://learn.microsoft.com/graph/api/resources/x509certificateuserbinding?view=graph-rest-1.0)
