# EventListener.Read.All

> Allows the app to read your organization's authentication event listeners on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EventListener.Read.All.html
Last changed: 2026-12-16 (9 APIs added)
Data checked: 2026-12-23

## Permission types

### Application

- Display name: Read all authentication event listeners
- Description: Allows the app to read your organization's authentication event listeners without a signed-in user.
- ID: b7f6385c-6ce6-4639-a480-e23c42ed9784
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's authentication event listeners
- Description: Allows the app to read your organization's authentication event listeners on behalf of the signed-in user.
- ID: f7dd3bed-5eec-48da-bc73-1c0ef50bc9a1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (30)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/authenticationEventListeners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventListener, Get-MgBetaIdentityAuthenticationEventListener |
| GET | `/identity/authenticationEventListeners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventListener, Get-MgBetaIdentityAuthenticationEventListener |
| GET | `/identity/authenticationEventListeners/{id}/conditions/applications/includeApplications` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAccountTakeoverProtectionStartListener/handler/microsoft.graph.onAccountTakeoverProtectionStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionListener/handler/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionStartListener/handler/microsoft.graph.onAttributeCollectionStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAttributeCollectionSubmitListener/handler/microsoft.graph.onAttributeCollectionSubmitCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onAuthenticationMethodLoadStartListener/handler/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onEmailOtpSendListener/handler/microsoft.graph.onOtpSendCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onFraudProtectionLoadStartListener/handler/microsoft.graph.onFraudProtectionLoadStartExternalUsersAuthHandler/signUp/microsoft.graph.fraudProtectionProviderConfiguration/fraudProtectionProvider` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPageRenderStartListener/handler/microsoft.graph.onPageRenderStartBrandingOverrideHandler/brandingTheme` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPageRenderStartListener/handler/microsoft.graph.onPageRenderStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onPasswordUpdateListener/handler/microsoft.graph.onPasswordUpdateCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventListeners/{id}/microsoft.graph.onVerifiedIdClaimValidationListener/handler/microsoft.graph.onVerifiedIdClaimValidationCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlow, Get-MgBetaIdentityAuthenticationEventFlow |
| GET | `/identity/authenticationEventsFlows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlow, Get-MgBetaIdentityAuthenticationEventFlow |
| GET | `/identity/authenticationEventsFlows/{id}/conditions/applications/includeApplications/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlowIncludeApplication, Get-MgBetaIdentityAuthenticationEventFlowIncludeApplication |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollection/microsoft.graph.onAttributeCollectionExternalUsersSelfServiceSignUp/attributes/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlowAsOnAttributeCollectionExternalUserSelfServiceSignUpAttribute, Get-MgBetaIdentityAuthenticationEventFlowAsOnAttributeCollectionExternalUserSelfServiceSignUpAttribute |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollectionStart/microsoft.graph.onAttributeCollectionStartCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAttributeCollectionSubmit/microsoft.graph.onAttributeCollectionSubmitCustomExtensionHandler/customExtension` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviders/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProvider, Get-MgBetaIdentityAuthenticationEventFlowAsOnAuthenticationMethodLoadStartExternalUserSelfServiceSignUpIdentityProvider |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviderSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/onAuthenticationMethodLoadStart/microsoft.graph.onAuthenticationMethodLoadStartExternalUsersSelfServiceSignUp/identityProviderSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/authenticationEventsFlows/{id}/microsoft.graph.externalUsersSelfServiceSignUpEventsFlow/orchestrationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages/{id}/steps` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/signUpOrchestrationPolicies/{id}/stages/{id}/steps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [authenticationConditionApplication](https://learn.microsoft.com/graph/api/resources/authenticationconditionapplication?view=graph-rest-1.0)
- [authenticationEventListener](https://learn.microsoft.com/graph/api/resources/authenticationeventlistener?view=graph-rest-1.0)
- [authenticationEventsFlow](https://learn.microsoft.com/graph/api/resources/authenticationeventsflow?view=graph-rest-1.0)
- [externalUsersSelfServiceSignUpEventsFlow](https://learn.microsoft.com/graph/api/resources/externalusersselfservicesignupeventsflow?view=graph-rest-1.0)
- [identityProviderBase](https://learn.microsoft.com/graph/api/resources/identityproviderbase?view=graph-rest-1.0)
- [identityUserFlowAttribute](https://learn.microsoft.com/graph/api/resources/identityuserflowattribute?view=graph-rest-1.0)
- [onAttributeCollectionListener](https://learn.microsoft.com/graph/api/resources/onattributecollectionlistener?view=graph-rest-1.0)
- [onAttributeCollectionStartListener](https://learn.microsoft.com/graph/api/resources/onattributecollectionstartlistener?view=graph-rest-1.0)
- [onAttributeCollectionSubmitListener](https://learn.microsoft.com/graph/api/resources/onattributecollectionsubmitlistener?view=graph-rest-1.0)
- [onAuthenticationMethodLoadStartListener](https://learn.microsoft.com/graph/api/resources/onauthenticationmethodloadstartlistener?view=graph-rest-1.0)
- [onEmailOtpSendListener](https://learn.microsoft.com/graph/api/resources/onemailotpsendlistener?view=graph-rest-1.0)
- [onFraudProtectionLoadStartListener](https://learn.microsoft.com/graph/api/resources/onfraudprotectionloadstartlistener?view=graph-rest-1.0)
- [onInteractiveAuthFlowStartListener](https://learn.microsoft.com/graph/api/resources/oninteractiveauthflowstartlistener?view=graph-rest-1.0)
- [onPasswordSubmitListener](https://learn.microsoft.com/graph/api/resources/onpasswordsubmitlistener?view=graph-rest-1.0)
- [onPhoneMethodLoadStartListener](https://learn.microsoft.com/graph/api/resources/onphonemethodloadstartlistener?view=graph-rest-1.0)
- [onTokenIssuanceStartListener](https://learn.microsoft.com/graph/api/resources/ontokenissuancestartlistener?view=graph-rest-1.0)
- [onUserCreateStartListener](https://learn.microsoft.com/graph/api/resources/onusercreatestartlistener?view=graph-rest-1.0)
- [onVerifiedIdClaimValidationListener](https://learn.microsoft.com/graph/api/resources/onverifiedidclaimvalidationlistener?view=graph-rest-1.0)
