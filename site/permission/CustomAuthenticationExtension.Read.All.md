# CustomAuthenticationExtension.Read.All

> Allows the app to read your organization's custom authentication extensions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CustomAuthenticationExtension.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all custom authentication extensions
- Description: Allows the app to read your organization's custom authentication extensions without a signed-in user.
- ID: 88bb2658-5d9e-454f-aacd-a3933e079526
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's custom authentication extensions
- Description: Allows the app to read your organization's custom authentication extensions on behalf of the signed-in user.
- ID: b2052569-c98c-4f36-a5fb-43e5c111e6d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/customAuthenticationExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityCustomAuthenticationExtension, Get-MgBetaIdentityCustomAuthenticationExtension |
| GET | `/identity/customAuthenticationExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityCustomAuthenticationExtension, Get-MgBetaIdentityCustomAuthenticationExtension |
| POST | `/identity/customAuthenticationExtensions/{id}/validateAuthenticationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Test-MgIdentityCustomAuthenticationExtensionAuthenticationConfiguration, Test-MgBetaIdentityCustomAuthenticationExtensionAuthenticationConfiguration |
| POST | `/identity/customAuthenticationExtensions/validateAuthenticationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [authenticationConfigurationValidation](https://learn.microsoft.com/graph/api/resources/authenticationconfigurationvalidation?view=graph-rest-1.0)
- [customAuthenticationExtension](https://learn.microsoft.com/graph/api/resources/customauthenticationextension?view=graph-rest-1.0)
- [customExtensionEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionendpointconfiguration?view=graph-rest-1.0)
- [onAttributeCollectionStartCustomExtension](https://learn.microsoft.com/graph/api/resources/onattributecollectionstartcustomextension?view=graph-rest-1.0)
- [onAttributeCollectionSubmitCustomExtension](https://learn.microsoft.com/graph/api/resources/onattributecollectionsubmitcustomextension?view=graph-rest-1.0)
- [onPasswordSubmitCustomExtension](https://learn.microsoft.com/graph/api/resources/onpasswordsubmitcustomextension?view=graph-rest-1.0)
- [onTokenIssuanceStartCustomExtension](https://learn.microsoft.com/graph/api/resources/ontokenissuancestartcustomextension?view=graph-rest-1.0)
- [onVerifiedIdClaimValidationCustomExtension](https://learn.microsoft.com/graph/api/resources/onverifiedidclaimvalidationcustomextension?view=graph-rest-1.0)
