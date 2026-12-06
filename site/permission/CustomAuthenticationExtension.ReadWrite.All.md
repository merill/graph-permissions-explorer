# CustomAuthenticationExtension.ReadWrite.All

> Allows the app to read or write your organization's custom authentication extensions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CustomAuthenticationExtension.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all custom authentication extensions
- Description: Allows the app to read or write your organization's custom authentication extensions without a signed-in user.
- ID: c2667967-7050-4e7e-b059-4cbbb3811d03
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's custom authentication extensions
- Description: Allows the app to read or write your organization's custom authentication extensions on behalf of the signed-in user.
- ID: 8dfcf82f-15d0-43b3-bc78-a958a13a5792
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/customAuthenticationExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityCustomAuthenticationExtension, Get-MgBetaIdentityCustomAuthenticationExtension |
| POST | `/identity/customAuthenticationExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityCustomAuthenticationExtension, New-MgBetaIdentityCustomAuthenticationExtension |
| GET | `/identity/customAuthenticationExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityCustomAuthenticationExtension, Get-MgBetaIdentityCustomAuthenticationExtension |
| PATCH | `/identity/customAuthenticationExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityCustomAuthenticationExtension, Update-MgBetaIdentityCustomAuthenticationExtension |
| DELETE | `/identity/customAuthenticationExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityCustomAuthenticationExtension, Remove-MgBetaIdentityCustomAuthenticationExtension |
| POST | `/identity/customAuthenticationExtensions/{id}/validateAuthenticationConfiguration` | v1.0, beta | Application, Delegated |  | CustomAuthenticationExtension.Read.All (Application) | Test-MgIdentityCustomAuthenticationExtensionAuthenticationConfiguration, Test-MgBetaIdentityCustomAuthenticationExtensionAuthenticationConfiguration |
| POST | `/identity/customAuthenticationExtensions/validateAuthenticationConfiguration` | v1.0, beta | Application, Delegated |  | CustomAuthenticationExtension.Read.All (Application) |  |

## Data it exposes

- [authenticationConfigurationValidation](https://learn.microsoft.com/graph/api/resources/authenticationconfigurationvalidation?view=graph-rest-1.0)
- [customAuthenticationExtension](https://learn.microsoft.com/graph/api/resources/customauthenticationextension?view=graph-rest-1.0)
- [customCalloutExtension](https://learn.microsoft.com/graph/api/resources/customcalloutextension?view=graph-rest-1.0)
- [customExtensionAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionauthenticationconfiguration?view=graph-rest-1.0)
- [customExtensionBehaviorOnError](https://learn.microsoft.com/graph/api/resources/customextensionbehavioronerror?view=graph-rest-1.0)
- [customExtensionClientConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionclientconfiguration?view=graph-rest-1.0)
- [customExtensionEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionendpointconfiguration?view=graph-rest-1.0)
- [onAttributeCollectionStartCustomExtension](https://learn.microsoft.com/graph/api/resources/onattributecollectionstartcustomextension?view=graph-rest-1.0)
- [onAttributeCollectionStartCustomExtensionHandler](https://learn.microsoft.com/graph/api/resources/onattributecollectionstartcustomextensionhandler?view=graph-rest-1.0)
- [onAttributeCollectionSubmitCustomExtension](https://learn.microsoft.com/graph/api/resources/onattributecollectionsubmitcustomextension?view=graph-rest-1.0)
- [onAttributeCollectionSubmitCustomExtensionHandler](https://learn.microsoft.com/graph/api/resources/onattributecollectionsubmitcustomextensionhandler?view=graph-rest-1.0)
- [onPasswordSubmitCustomExtension](https://learn.microsoft.com/graph/api/resources/onpasswordsubmitcustomextension?view=graph-rest-1.0)
- [onTokenIssuanceStartCustomExtension](https://learn.microsoft.com/graph/api/resources/ontokenissuancestartcustomextension?view=graph-rest-1.0)
- [onVerifiedIdClaimValidationCustomExtension](https://learn.microsoft.com/graph/api/resources/onverifiedidclaimvalidationcustomextension?view=graph-rest-1.0)
