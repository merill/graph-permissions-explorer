# Policy.Read.All

> Allows the app to read your organization's policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.Read.All.html
Last changed: 2026-12-16 (2 APIs added)
Data checked: 2026-12-16

## Permission types

### Application

- Display name: Read your organization's policies
- Description: Allows the app to read all your organization's policies without a signed in user.
- ID: 246dd0d5-5bd0-4def-940b-0421030a5b68
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's policies
- Description: Allows the app to read your organization's policies on behalf of the signed-in user.
- ID: 572fea84-0151-49b2-9301-11cb16974376
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (195)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications(appId='{id}')/tokenIssuancePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications(appId='{id}')/tokenIssuancePolicies/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications(appId='{id}')/tokenIssuancePolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications(appid={id})/tokenissuancepolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appid={id})/tokenlifetimepolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications/{id}/tokenissuancepolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}/tokenIssuancePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplicationTokenIssuancePolicy, Get-MgBetaApplicationTokenIssuancePolicy |
| DELETE | `/applications/{id}/tokenissuancepolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/tokenIssuancePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgApplicationTokenIssuancePolicyTokenIssuancePolicyByRef, Remove-MgBetaApplicationTokenIssuancePolicyTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenIssuancePolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgApplicationTokenIssuancePolicyByRef, New-MgBetaApplicationTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenlifetimepolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplicationTokenLifetimePolicy, Get-MgBetaApplicationTokenLifetimePolicy |
| DELETE | `/applications/{id}/tokenlifetimepolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgApplicationTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaApplicationTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/applications/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgApplicationTokenLifetimePolicyByRef, New-MgBetaApplicationTokenLifetimePolicyByRef |
| GET | `/directory/authenticationMethodDevices/hardwareOathDevices` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| GET | `/directory/authenticationMethodDevices/hardwareOathDevices/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalAccess/authenticationStrength/authenticationMethodModes/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalaccess/authenticationstrength/combinations` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalAccess/authenticationStrength/policies/{id}/combinationConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/identity/conditionalaccess/claimProviders` | beta | Delegated | Delegated |  |  |
| POST | `/identity/conditionalaccess/claimProviders` | beta | Delegated | Delegated |  |  |
| PATCH | `/identity/conditionalaccess/claimProviders/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/identity/conditionalaccess/claimProviders/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/identity/conditionalaccess/claimProviders/{id}/validate` | beta | Delegated | Delegated |  |  |
| GET | `/identity/conditionalaccess/claimProviders/getControls` | beta | Delegated | Delegated |  |  |
| GET | `/identity/conditionalaccess/classicpolicies` | beta | Delegated | Delegated |  |  |
| PATCH | `/identity/conditionalaccess/classicpolicies/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/identity/conditionalAccess/evaluate` | v1.0, beta | Application, Delegated |  | Policy.Read.ConditionalAccess (Application) | Test-MgIdentityConditionalAccess, Test-MgBetaIdentityConditionalAccess |
| GET | `/identity/conditionalAccess/namedLocations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessNamedLocation, Get-MgBetaIdentityConditionalAccessNamedLocation |
| POST | `/identity/conditionalAccess/namedLocations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityConditionalAccessNamedLocation, New-MgBetaIdentityConditionalAccessNamedLocation |
| GET | `/identity/conditionalAccess/namedLocations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessNamedLocation, Get-MgBetaIdentityConditionalAccessNamedLocation |
| PATCH | `/identity/conditionalAccess/namedLocations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityConditionalAccessNamedLocation, Update-MgBetaIdentityConditionalAccessNamedLocation |
| DELETE | `/identity/conditionalAccess/namedLocations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityConditionalAccessNamedLocation, Remove-MgBetaIdentityConditionalAccessNamedLocation |
| GET | `/identity/conditionalAccess/plans` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/conditionalAccess/plans` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/conditionalAccess/plans/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/conditionalAccess/plans/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/conditionalaccess/plans/{id}/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/conditionalaccess/plans/{id}/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identity/conditionalAccess/plans/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/conditionalAccess/plans/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/policies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessPolicy, Get-MgBetaIdentityConditionalAccessPolicy |
| POST | `/identity/conditionalAccess/policies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityConditionalAccessPolicy, New-MgBetaIdentityConditionalAccessPolicy |
| GET | `/identity/conditionalAccess/policies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessPolicy, Get-MgBetaIdentityConditionalAccessPolicy |
| PATCH | `/identity/conditionalAccess/policies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityConditionalAccessPolicy, Update-MgBetaIdentityConditionalAccessPolicy |
| DELETE | `/identity/conditionalAccess/policies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityConditionalAccessPolicy, Remove-MgBetaIdentityConditionalAccessPolicy |
| GET | `/identity/conditionalAccess/templates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessTemplate, Get-MgBetaIdentityConditionalAccessTemplate |
| GET | `/identity/conditionalAccess/templates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessTemplate, Get-MgBetaIdentityConditionalAccessTemplate |
| GET | `/identity/conditionalaccess/vpnconnectivitycertificates` | beta | Delegated | Delegated |  |  |
| POST | `/identity/conditionalaccess/vpnconnectivitycertificates` | beta | Delegated | Delegated |  |  |
| GET | `/identity/conditionalaccess/vpnconnectivitycertificates/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/identity/conditionalaccess/vpnconnectivitycertificates/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/identity/conditionalaccess/vpnconnectivitycertificates/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/identity/conditionalaccess/vpnconnectivitycertificates/{id}/downloadbase64certificate` | beta | Delegated | Delegated |  |  |
| GET | `/identity/conditionalaccess/vpnconnectivitycertificates/{id}/downloadcertificate` | beta | Delegated | Delegated |  |  |
| GET | `/identity/continuousAccessEvaluationPolicy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityContinuouAccessEvaluationPolicy |
| PATCH | `/identity/continuousAccessEvaluationPolicy` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityContinuouAccessEvaluationPolicy |
| GET | `/identity/events/onSignupStart` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/events/onSignupStart/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/securitydefaults` | beta | Application, Delegated |  |  |  |
| GET | `/identity/securitydefaults/rules` | beta | Application, Delegated |  |  |  |
| GET | `/identity/securitydefaults/rules/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/accessReviews/policy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceAccessReviewPolicy |
| GET | `/me/authentication/requirements` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationRequirement |
| GET | `/policies/accessReviewPolicy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyAccessReviewPolicy |
| GET | `/policies/activityBasedTimeoutPolicies` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgPolicyActivityBasedTimeoutPolicy |
| GET | `/policies/activityBasedTimeoutPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyActivityBasedTimeoutPolicy, Get-MgBetaPolicyActivityBasedTimeoutPolicy |
| GET | `/policies/adminConsentRequestPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAdminConsentRequestPolicy, Get-MgBetaPolicyAdminConsentRequestPolicy |
| GET | `/policies/appManagementPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAppManagementPolicy, Get-MgBetaPolicyAppManagementPolicy |
| GET | `/policies/appManagementPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAppManagementPolicy, Get-MgBetaPolicyAppManagementPolicy |
| GET | `/policies/appManagementPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAppManagementPolicyApplyTo, Get-MgBetaPolicyAppManagementPolicyApplyTo |
| GET | `/policies/authenticationFlowsPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthenticationFlowPolicy, Get-MgBetaPolicyAuthenticationFlowPolicy |
| GET | `/policies/authenticationMethodsPolicy` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationMethodPolicy, Get-MgBetaPolicyAuthenticationMethodPolicy |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration, Get-MgBetaPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration |
| GET | `/policies/authenticationmethodspolicy/authenticationmethodconfigurations/{id}/microsoft.graph.passwordauthenticationmethodconfiguration/passwordmanagementpolicy` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/VerifiableCredentials` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) |  |
| GET | `/policies/authenticationStrengthPolicies` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Get-MgPolicyAuthenticationStrengthPolicy, Get-MgBetaPolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/{id}/usage` | v1.0, beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Invoke-MgUsagePolicyAuthenticationStrengthPolicy, Invoke-MgBetaUsagePolicyAuthenticationStrengthPolicy |
| GET | `/policies/authenticationStrengthPolicies/findByMethodMode(authenticationMethodModes={id})` | beta | Application, Delegated |  | Policy.Read.AuthenticationMethod (Application) | Find-MgBetaPolicyAuthenticationStrengthPolicyByMethodMode |
| GET | `/policies/authorizationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthorizationPolicy, Get-MgBetaPolicyAuthorizationPolicy |
| GET | `/policies/b2cAuthenticationMethodsPolicy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyB2CAuthenticationMethodPolicy |
| GET | `/policies/claimsMappingPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyClaimMappingPolicy, Get-MgBetaPolicyClaimMappingPolicy |
| GET | `/policies/claimsMappingPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyClaimMappingPolicy, Get-MgBetaPolicyClaimMappingPolicy |
| GET | `/policies/claimsMappingPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyClaimMappingPolicyApplyTo, Get-MgBetaPolicyClaimMappingPolicyApplyTo |
| GET | `/policies/crossTenantAccessPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicy, Get-MgBetaPolicyCrossTenantAccessPolicy |
| GET | `/policies/crossTenantAccessPolicy/default` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyDefault, Get-MgBetaPolicyCrossTenantAccessPolicyDefault |
| GET | `/policies/crossTenantAccessPolicy/default/m365Capabilities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyDefaultM365Capability, Get-MgBetaPolicyCrossTenantAccessPolicyDefaultM365Capability |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarAvailabilityBasic` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarAvailabilityLimitedDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantLabelSync` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantMailTipsAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantMailTipsLimited` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantOpenProfileCard` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantPlacesDeskBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantPlacesRoomBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crossTenantAccessPolicy/partners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyPartner, Get-MgBetaPolicyCrossTenantAccessPolicyPartner |
| GET | `/policies/crossTenantAccessPolicy/partners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyPartner, Get-MgBetaPolicyCrossTenantAccessPolicyPartner |
| GET | `/policies/crossTenantAccessPolicy/partners/{id}/identitySynchronization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization, Get-MgBetaPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization |
| GET | `/policies/crossTenantAccessPolicy/partners/{id}/m365Capabilities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyPartnerM365Capability, Get-MgBetaPolicyCrossTenantAccessPolicyPartnerM365Capability |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityBasic` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityLimitedDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantGroupDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantLabelSync` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsLimited` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantOpenProfileCard` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesDeskBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesRoomBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantUserDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/m365CapabilityPartners` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationIdentitySynchronization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronization, Get-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronization |
| GET | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationPartnerConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfiguration, Get-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfiguration |
| GET | `/policies/defaultAppManagementPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyDefaultAppManagementPolicy, Get-MgBetaPolicyDefaultAppManagementPolicy |
| GET | `/policies/deletedItems/crossTenantPartners` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyDeletedItemCrossTenantPartner |
| GET | `/policies/deletedItems/crossTenantPartners/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyDeletedItemCrossTenantPartner |
| GET | `/policies/deviceRegistrationPolicy` | v1.0, beta | Delegated |  | Policy.Read.DeviceConfiguration (Delegated) | Get-MgPolicyDeviceRegistrationPolicy, Get-MgBetaPolicyDeviceRegistrationPolicy |
| GET | `/policies/externalIdentitiesPolicy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyExternalIdentityPolicy |
| GET | `/policies/federatedTokenValidationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyFederatedTokenValidationPolicy, Get-MgBetaPolicyFederatedTokenValidationPolicy |
| GET | `/policies/homeRealmDiscoveryPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyHomeRealmDiscoveryPolicy, Get-MgBetaPolicyHomeRealmDiscoveryPolicy |
| GET | `/policies/homeRealmDiscoveryPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyHomeRealmDiscoveryPolicy, Get-MgBetaPolicyHomeRealmDiscoveryPolicy |
| GET | `/policies/homeRealmDiscoveryPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyHomeRealmDiscoveryPolicyApplyTo, Get-MgBetaPolicyHomeRealmDiscoveryPolicyApplyTo |
| GET | `/policies/hybridAuthenticationPolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/identitySecurityDefaultsEnforcementPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyIdentitySecurityDefaultEnforcementPolicy, Get-MgBetaPolicyIdentitySecurityDefaultEnforcementPolicy |
| PATCH | `/policies/identitySecurityDefaultsEnforcementPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyIdentitySecurityDefaultEnforcementPolicy, Update-MgBetaPolicyIdentitySecurityDefaultEnforcementPolicy |
| GET | `/policies/mobileAppManagementPolicies` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileAppManagementPolicy |
| GET | `/policies/mobileAppManagementPolicies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileAppManagementPolicy |
| GET | `/policies/mobileAppManagementPolicies/{id}/includedGroups` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileAppManagementPolicyIncludedGroup |
| GET | `/policies/mobileDeviceManagementPolicies` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileDeviceManagementPolicy |
| GET | `/policies/mobileDeviceManagementPolicies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileDeviceManagementPolicy |
| GET | `/policies/mobileDeviceManagementPolicies/{id}/includedGroups` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileDeviceManagementPolicyIncludedGroup |
| GET | `/policies/passwordmanagementpolicy` | beta | Application, Delegated |  |  |  |
| GET | `/policies/tokenissuancepolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenIssuancePolicy, Get-MgBetaPolicyTokenIssuancePolicy |
| GET | `/policies/tokenIssuancePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenIssuancePolicy, Get-MgBetaPolicyTokenIssuancePolicy |
| GET | `/policies/tokenIssuancePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenIssuancePolicyApplyTo, Get-MgBetaPolicyTokenIssuancePolicyApplyTo |
| GET | `/policies/tokenLifetimePolicies` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenLifetimePolicy |
| GET | `/policies/tokenLifetimePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenLifetimePolicy, Get-MgBetaPolicyTokenLifetimePolicy |
| GET | `/policies/tokenLifetimePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenLifetimePolicyApplyTo, Get-MgBetaPolicyTokenLifetimePolicyApplyTo |
| GET | `/servicePrincipals(appId='{id}')/claimsMappingPolicies` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/serviceprincipals(appid={id})/claimsmappingpolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/claimsmappingpolicies/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/tokenlifetimepolicies` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals/{id}/claimsmappingpolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/claimsMappingPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalClaimMappingPolicy, Get-MgBetaServicePrincipalClaimMappingPolicy |
| DELETE | `/serviceprincipals/{id}/claimsmappingpolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef, Remove-MgBetaServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef |
| POST | `/servicePrincipals/{id}/claimsMappingPolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalClaimMappingPolicyByRef, New-MgBetaServicePrincipalClaimMappingPolicyByRef |
| POST | `/serviceprincipals/{id}/homerealmdiscoverypolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalHomeRealmDiscoveryPolicy, Get-MgBetaServicePrincipalHomeRealmDiscoveryPolicy |
| DELETE | `/serviceprincipals/{id}/homerealmdiscoverypolicies/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef, Remove-MgBetaServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef |
| POST | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalHomeRealmDiscoveryPolicyByRef, New-MgBetaServicePrincipalHomeRealmDiscoveryPolicyByRef |
| POST | `/serviceprincipals/{id}/tokenlifetimepolicies` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalTokenLifetimePolicy, Get-MgBetaServicePrincipalTokenLifetimePolicy |
| DELETE | `/servicePrincipals/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/servicePrincipals/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalTokenLifetimePolicyByRef, New-MgBetaServicePrincipalTokenLifetimePolicyByRef |
| GET | `/tenantRelationships/managedTenants/conditionalAccessPolicyCoverages` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantConditionalAccessPolicyCoverage |
| GET | `/tenantRelationships/managedTenants/conditionalAccessPolicyCoverages/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantConditionalAccessPolicyCoverage |
| GET | `/trustFramework/policies/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkPolicy |
| GET | `/trustframework/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkPolicy |
| GET | `/trustFramework/policies/{id}/$value` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTrustFrameworkPolicyContent |
| GET | `/users/{id}/authentication/requirements` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationRequirement |
| GET | `/users/{id}/authentication/signInPreferences` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationSignInPreference |
| GET | `policies/activityBasedTimeoutPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `policies/tokenIssuancePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `policies/tokenLifetimePolicies` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [accessReviewPolicy](https://learn.microsoft.com/graph/api/resources/accessreviewpolicy?view=graph-rest-1.0)
- [activityBasedTimeoutPolicy](https://learn.microsoft.com/graph/api/resources/activitybasedtimeoutpolicy?view=graph-rest-1.0)
- [adminConsentRequestPolicy](https://learn.microsoft.com/graph/api/resources/adminconsentrequestpolicy?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [authenticationCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/authenticationcombinationconfiguration?view=graph-rest-1.0)
- [authenticationFlowsPolicy](https://learn.microsoft.com/graph/api/resources/authenticationflowspolicy?view=graph-rest-1.0)
- [authenticationListener](https://learn.microsoft.com/graph/api/resources/authenticationlistener?view=graph-rest-1.0)
- [authenticationMethodModeDetail](https://learn.microsoft.com/graph/api/resources/authenticationmethodmodedetail?view=graph-rest-1.0)
- [authenticationMethodsPolicy](https://learn.microsoft.com/graph/api/resources/authenticationmethodspolicy?view=graph-rest-1.0)
- [authenticationStrengthPolicy](https://learn.microsoft.com/graph/api/resources/authenticationstrengthpolicy?view=graph-rest-1.0)
- [authenticationStrengthUsage](https://learn.microsoft.com/graph/api/resources/authenticationstrengthusage?view=graph-rest-1.0)
- [authorizationPolicy](https://learn.microsoft.com/graph/api/resources/authorizationpolicy?view=graph-rest-1.0)
- [b2cAuthenticationMethodsPolicy](https://learn.microsoft.com/graph/api/resources/b2cauthenticationmethodspolicy?view=graph-rest-1.0)
- [claimsMappingPolicy](https://learn.microsoft.com/graph/api/resources/claimsmappingpolicy?view=graph-rest-1.0)
- [compliantNetworkNamedLocation](https://learn.microsoft.com/graph/api/resources/compliantnetworknamedlocation?view=graph-rest-1.0)
- [conditionalAccessApplications](https://learn.microsoft.com/graph/api/resources/conditionalaccessapplications?view=graph-rest-1.0)
- [conditionalAccessConditionSet](https://learn.microsoft.com/graph/api/resources/conditionalaccessconditionset?view=graph-rest-1.0)
- [conditionalAccessGrantControls](https://learn.microsoft.com/graph/api/resources/conditionalaccessgrantcontrols?view=graph-rest-1.0)
- [conditionalAccessPolicy](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicy?view=graph-rest-1.0)
- [conditionalAccessPolicyPlan](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyplan?view=graph-rest-1.0)
- [conditionalAccessPolicyRule](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyrule?view=graph-rest-1.0)
- [conditionalAccessPolicyRuleControls](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyrulecontrols?view=graph-rest-1.0)
- [conditionalAccessSessionControls](https://learn.microsoft.com/graph/api/resources/conditionalaccesssessioncontrols?view=graph-rest-1.0)
- [conditionalAccessTemplate](https://learn.microsoft.com/graph/api/resources/conditionalaccesstemplate?view=graph-rest-1.0)
- [conditionalAccessUsers](https://learn.microsoft.com/graph/api/resources/conditionalaccessusers?view=graph-rest-1.0)
- [continuousAccessEvaluationPolicy](https://learn.microsoft.com/graph/api/resources/continuousaccessevaluationpolicy?view=graph-rest-1.0)
- [crossTenantAccessPolicy](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicy?view=graph-rest-1.0)
- [crosstenantaccesspolicy-overview](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicy-overview?view=graph-rest-1.0)
- [crossTenantAccessPolicyConfigurationDefault](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyconfigurationdefault?view=graph-rest-1.0)
- [crossTenantAccessPolicyConfigurationPartner](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyconfigurationpartner?view=graph-rest-1.0)
- [crossTenantIdentitySyncPolicyPartner](https://learn.microsoft.com/graph/api/resources/crosstenantidentitysyncpolicypartner?view=graph-rest-1.0)
- [deviceRegistrationPolicy](https://learn.microsoft.com/graph/api/resources/deviceregistrationpolicy?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [externalAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethodconfiguration?view=graph-rest-1.0)
- [externalIdentitiesPolicy](https://learn.microsoft.com/graph/api/resources/externalidentitiespolicy?view=graph-rest-1.0)
- [federatedTokenValidationPolicy](https://learn.microsoft.com/graph/api/resources/federatedtokenvalidationpolicy?view=graph-rest-1.0)
- [fido2CombinationConfiguration](https://learn.microsoft.com/graph/api/resources/fido2combinationconfiguration?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [hardwareOathTokenAuthenticationMethodDevice](https://learn.microsoft.com/graph/api/resources/hardwareoathtokenauthenticationmethoddevice?view=graph-rest-1.0)
- [homeRealmDiscoveryPolicy](https://learn.microsoft.com/graph/api/resources/homerealmdiscoverypolicy?view=graph-rest-1.0)
- [identitySecurityDefaultsEnforcementPolicy](https://learn.microsoft.com/graph/api/resources/identitysecuritydefaultsenforcementpolicy?view=graph-rest-1.0)
- [invokeUserFlowListener](https://learn.microsoft.com/graph/api/resources/invokeuserflowlistener?view=graph-rest-1.0)
- [ipNamedLocation](https://learn.microsoft.com/graph/api/resources/ipnamedlocation?view=graph-rest-1.0)
- [ipRange](https://learn.microsoft.com/graph/api/resources/iprange?view=graph-rest-1.0)
- [m365-cross-tenant-access-policy-overview](https://learn.microsoft.com/graph/api/resources/m365-cross-tenant-access-policy-overview?view=graph-rest-1.0)
- [m365CapabilityBase](https://learn.microsoft.com/graph/api/resources/m365capabilitybase?view=graph-rest-1.0)
- [conditionalAccessPolicyCoverage](https://learn.microsoft.com/graph/api/resources/managedtenants-conditionalaccesspolicycoverage?view=graph-rest-1.0)
- [mobilityManagementPolicy](https://learn.microsoft.com/graph/api/resources/mobilitymanagementpolicy?view=graph-rest-1.0)
- [multiTenantOrganizationIdentitySyncPolicyTemplate](https://learn.microsoft.com/graph/api/resources/multitenantorganizationidentitysyncpolicytemplate?view=graph-rest-1.0)
- [multiTenantOrganizationPartnerConfigurationTemplate](https://learn.microsoft.com/graph/api/resources/multitenantorganizationpartnerconfigurationtemplate?view=graph-rest-1.0)
- [namedLocation](https://learn.microsoft.com/graph/api/resources/namedlocation?view=graph-rest-1.0)
- [policyDeletableItem](https://learn.microsoft.com/graph/api/resources/policydeletableitem?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [signInConditions](https://learn.microsoft.com/graph/api/resources/signinconditions?view=graph-rest-1.0)
- [signInContext](https://learn.microsoft.com/graph/api/resources/signincontext?view=graph-rest-1.0)
- [signInIdentity](https://learn.microsoft.com/graph/api/resources/signinidentity?view=graph-rest-1.0)
- [strongAuthenticationRequirements](https://learn.microsoft.com/graph/api/resources/strongauthenticationrequirements?view=graph-rest-1.0)
- [tokenIssuancePolicy](https://learn.microsoft.com/graph/api/resources/tokenissuancepolicy?view=graph-rest-1.0)
- [tokenLifetimePolicy](https://learn.microsoft.com/graph/api/resources/tokenlifetimepolicy?view=graph-rest-1.0)
- [trustFrameworkPolicy](https://learn.microsoft.com/graph/api/resources/trustframeworkpolicy?view=graph-rest-1.0)
- [verifiableCredentialsAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/verifiablecredentialsauthenticationmethodconfiguration?view=graph-rest-1.0)
- [whatIfAnalysisResult](https://learn.microsoft.com/graph/api/resources/whatifanalysisresult?view=graph-rest-1.0)
- [x509CertificateCombinationConfiguration](https://learn.microsoft.com/graph/api/resources/x509certificatecombinationconfiguration?view=graph-rest-1.0)
