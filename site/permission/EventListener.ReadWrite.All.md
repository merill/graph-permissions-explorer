# EventListener.ReadWrite.All

> Allows the app to read or write your organization's authentication event listeners on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EventListener.ReadWrite.All.html
Last changed: 2026-12-16 (14 APIs added)
Data checked: 2026-12-21

## Permission types

### Application

- Display name: Read and write all authentication event listeners
- Description: Allows the app to read or write your organization's authentication event listeners without a signed-in user.
- ID: 0edf5e9e-4ce8-468a-8432-d08631d18c43
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's authentication event listeners
- Description: Allows the app to read or write your organization's authentication event listeners on behalf of the signed-in user.
- ID: d11625a6-fe21-4fc6-8d3d-063eba5525ad
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (68)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/authenticationEventListeners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventListener, Get-MgBetaIdentityAuthenticationEventListener |
| POST | `/identity/authenticationEventListeners` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityAuthenticationEventListener, New-MgBetaIdentityAuthenticationEventListener |
| GET | `/identity/authenticationEventListeners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventListener, Get-MgBetaIdentityAuthenticationEventListener |
| PATCH | `/identity/authenticationEventListeners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityAuthenticationEventListener, Update-MgBetaIdentityAuthenticationEventListener |
| DELETE | `/identity/authenticationEventListeners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityAuthenticationEventListener, Remove-MgBetaIdentityAuthenticationEventListener |
| GET | `/identity/authenticationEventListeners/{id}/conditions/applications/includeApplications` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/authenticationEventListeners/{id}/conditions/applications/includeApplications` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/authenticationEventListeners/{id}/conditions/applications/includeApplications/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAccountTakeoverProtectionStartListener/handler/microsoft.graph.onAccountTakeoverProtectionStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAccountTakeoverProtectionStartListener/handler/microsoft.graph.onAccountTakeoverProtectionStartCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionListener/handler/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| DELETE | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionListener/handler/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionListener/handler/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionStartListener/handler/microsoft.graph.onAttributeCollectionStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionStartListener/handler/microsoft.graph.onAttributeCollectionStartCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionSubmitListener/handler/microsoft.graph.onAttributeCollectionSubmitCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionSubmitListener/handler/microsoft.graph.onAttributeCollectionSubmitCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAuthenticationMethodLoadStartListener/handler/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| DELETE | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAuthenticationMethodLoadStartListener/handler/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAuthenticationMethodLoadStartListener/handler/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onEmailOtpSendListener/handler/microsoft.graph.onOtpSendCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onEmailOtpSendListener/handler/microsoft.graph.onOtpSendCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onFraudProtectionLoadStartListener/handler/microsoft.graph.onFraudProtectionLoadStartExternalUsersAuthHandler/signUp/microsoft.graph.fraudProtectionProviderConfiguration/fraudProtectionProvider` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onFraudProtectionLoadStartListener/handler/microsoft.graph.onFraudProtectionLoadStartExternalUsersAuthHandler/signUp/microsoft.graph.fraudProtectionProviderConfiguration/fraudProtectionProvider/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPageRenderStartListener/handler/microsoft.graph.onPageRenderStartBrandingOverrideHandler/brandingTheme` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPageRenderStartListener/handler/microsoft.graph.onPageRenderStartBrandingOverrideHandler/brandingTheme/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPageRenderStartListener/handler/microsoft.graph.onPageRenderStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPageRenderStartListener/handler/microsoft.graph.onPageRenderStartCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPasswordUpdateListener/handler/microsoft.graph.onPasswordUpdateCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPasswordUpdateListener/handler/microsoft.graph.onPasswordUpdateCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onTokenIssuanceStartListener/handler/microsoft.graph.onTokenIssuanceStartCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onVerifiedIdClaimValidationListener/handler/microsoft.graph.onVerifiedIdClaimValidationCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventListeners/{id}/microsoft.graph.onVerifiedIdClaimValidationListener/handler/microsoft.graph.onVerifiedIdClaimValidationCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlow, Get-MgBetaIdentityAuthenticationEventFlow |
| POST | `/identity/authenticationEventsFlows` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityAuthenticationEventFlow, New-MgBetaIdentityAuthenticationEventFlow |
| GET | `/identity/authenticationEventsFlows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlow, Get-MgBetaIdentityAuthenticationEventFlow |
| PATCH | `/identity/authenticationEventsFlows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityAuthenticationEventFlow, Update-MgBetaIdentityAuthenticationEventFlow |
| DELETE | `/identity/authenticationEventsFlows/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgIdentityAuthenticationEventFlow |
| DELETE | `/identity/authenticationEventsFlows/{id}/` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityAuthenticationEventFlow |
| POST | `/identity/authenticationEventsFlows/{id}/conditions/applications/includeApplications` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityAuthenticationEventFlowIncludeApplication, New-MgBetaIdentityAuthenticationEventFlowIncludeApplication |
| GET | `/identity/authenticationEventsFlows/{id}/conditions/applications/includeApplications/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlowIncludeApplication, Get-MgBetaIdentityAuthenticationEventFlowIncludeApplication |
| DELETE | `/identity/authenticationEventsFlows/{id}/conditions/applications/includeApplications/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityAuthenticationEventFlowIncludeApplication, Remove-MgBetaIdentityAuthenticationEventFlowIncludeApplication |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollection/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes/` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) | Get-MgIdentityAuthenticationEventFlowAsOnAttributeCollectionExternalUserSelfServiceSignUpAttribute, Get-MgBetaIdentityAuthenticationEventFlowAsOnAttributeCollectionExternalUserSelfServiceSignUpAttribute |
| DELETE | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollection/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityAuthenticationEventFlowAsOnGraphAPretributeCollectionExternalUserSelfServiceSignUpAttributeIdentityUserFlowAttributeByRef, Remove-MgBetaIdentityAuthenticationEventFlowAsOnGraphAPretributeCollectionExternalUserSelfServiceSignUpAttributeIdentityUserFlowAttributeByRef |
| POST | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollection/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityAuthenticationEventFlowAsOnGraphAPretributeCollectionExternalUserSelfServiceSignUpAttributeByRef, New-MgBetaIdentityAuthenticationEventFlowAsOnGraphAPretributeCollectionExternalUserSelfServiceSignUpAttributeByRef |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollectionStart/microsoft.graph.onAttributeCollectionStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollectionStart/microsoft.graph.onAttributeCollectionStartCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollectionSubmit/microsoft.graph.onAttributeCollectionSubmitCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PUT | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollectionSubmit/microsoft.graph.onAttributeCollectionSubmitCustomExtensionHandler/customExtension/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders/` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) | Get-MgIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProvider, Get-MgBetaIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProvider |
| DELETE | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProviderBaseByRef, Remove-MgBetaIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProviderBaseByRef |
| POST | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProviderByRef, New-MgBetaIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProviderByRef |
| DELETE | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders/$ref` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProviderByRef |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviderSettings` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviderSettings/{id}` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PATCH | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviderSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/orchestrationPolicy` | v1.0, beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| DELETE | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/orchestrationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies` | beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| POST | `/identity/signUpOrchestrationPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}` | beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PATCH | `/identity/signUpOrchestrationPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages` | beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages/{id}` | beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| PATCH | `/identity/signUpOrchestrationPolicies/{id}/stages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages/{id}/steps` | beta | Application, Delegated |  | EventListener.Read.All (Application) |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages/{id}/steps/{id}` | beta | Application, Delegated |  | EventListener.Read.All (Application) |  |

## Data it exposes

- [authenticationConditionApplication](https://learn.microsoft.com/graph/api/resources/authenticationconditionapplication?view=graph-rest-1.0)
- [authenticationConditions](https://learn.microsoft.com/graph/api/resources/authenticationconditions?view=graph-rest-1.0)
- [authenticationEventListener](https://learn.microsoft.com/graph/api/resources/authenticationeventlistener?view=graph-rest-1.0)
- [authenticationEventsFlow](https://learn.microsoft.com/graph/api/resources/authenticationeventsflow?view=graph-rest-1.0)
- [externalUsersSelfServiceSignUpEventsFlow](https://learn.microsoft.com/graph/api/resources/externalusersselfservicesignupeventsflow?view=graph-rest-1.0)
- [identityProviderBase](https://learn.microsoft.com/graph/api/resources/identityproviderbase?view=graph-rest-1.0)
- [identityUserFlowAttribute](https://learn.microsoft.com/graph/api/resources/identityuserflowattribute?view=graph-rest-1.0)
- [onAttributeCollectionHandler](https://learn.microsoft.com/graph/api/resources/onattributecollectionhandler?view=graph-rest-1.0)
- [onAttributeCollectionListener](https://learn.microsoft.com/graph/api/resources/onattributecollectionlistener?view=graph-rest-1.0)
- [onAttributeCollectionStartHandler](https://learn.microsoft.com/graph/api/resources/onattributecollectionstarthandler?view=graph-rest-1.0)
- [onAttributeCollectionStartListener](https://learn.microsoft.com/graph/api/resources/onattributecollectionstartlistener?view=graph-rest-1.0)
- [onAttributeCollectionSubmitHandler](https://learn.microsoft.com/graph/api/resources/onattributecollectionsubmithandler?view=graph-rest-1.0)
- [onAttributeCollectionSubmitListener](https://learn.microsoft.com/graph/api/resources/onattributecollectionsubmitlistener?view=graph-rest-1.0)
- [onAuthenticationMethodLoadStartHandler](https://learn.microsoft.com/graph/api/resources/onauthenticationmethodloadstarthandler?view=graph-rest-1.0)
- [onAuthenticationMethodLoadStartListener](https://learn.microsoft.com/graph/api/resources/onauthenticationmethodloadstartlistener?view=graph-rest-1.0)
- [onEmailOtpSendListener](https://learn.microsoft.com/graph/api/resources/onemailotpsendlistener?view=graph-rest-1.0)
- [onFraudProtectionLoadStartHandler](https://learn.microsoft.com/graph/api/resources/onfraudprotectionloadstarthandler?view=graph-rest-1.0)
- [onFraudProtectionLoadStartListener](https://learn.microsoft.com/graph/api/resources/onfraudprotectionloadstartlistener?view=graph-rest-1.0)
- [onInteractiveAuthFlowStartHandler](https://learn.microsoft.com/graph/api/resources/oninteractiveauthflowstarthandler?view=graph-rest-1.0)
- [onInteractiveAuthFlowStartListener](https://learn.microsoft.com/graph/api/resources/oninteractiveauthflowstartlistener?view=graph-rest-1.0)
- [onPasswordSubmitHandler](https://learn.microsoft.com/graph/api/resources/onpasswordsubmithandler?view=graph-rest-1.0)
- [onPasswordSubmitListener](https://learn.microsoft.com/graph/api/resources/onpasswordsubmitlistener?view=graph-rest-1.0)
- [onPhoneMethodLoadStartHandler](https://learn.microsoft.com/graph/api/resources/onphonemethodloadstarthandler?view=graph-rest-1.0)
- [onPhoneMethodLoadStartListener](https://learn.microsoft.com/graph/api/resources/onphonemethodloadstartlistener?view=graph-rest-1.0)
- [onTokenIssuanceStartHandler](https://learn.microsoft.com/graph/api/resources/ontokenissuancestarthandler?view=graph-rest-1.0)
- [onTokenIssuanceStartListener](https://learn.microsoft.com/graph/api/resources/ontokenissuancestartlistener?view=graph-rest-1.0)
- [onUserCreateStartHandler](https://learn.microsoft.com/graph/api/resources/onusercreatestarthandler?view=graph-rest-1.0)
- [onUserCreateStartListener](https://learn.microsoft.com/graph/api/resources/onusercreatestartlistener?view=graph-rest-1.0)
- [onVerifiedIdClaimValidationCustomExtensionHandler](https://learn.microsoft.com/graph/api/resources/onverifiedidclaimvalidationcustomextensionhandler?view=graph-rest-1.0)
- [onVerifiedIdClaimValidationListener](https://learn.microsoft.com/graph/api/resources/onverifiedidclaimvalidationlistener?view=graph-rest-1.0)
