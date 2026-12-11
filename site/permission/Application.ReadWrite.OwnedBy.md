# Application.ReadWrite.OwnedBy

> Allows the app to create other applications, and fully manage those applications (read, update, update application secrets and delete), without a signed-in user.  It cannot update any apps that it is not an owner of.

Source: https://graphpermissions.merill.net/permission/Application.ReadWrite.OwnedBy.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Manage apps that this app creates or owns
- Description: Allows the app to create other applications, and fully manage those applications (read, update, update application secrets and delete), without a signed-in user.  It cannot update any apps that it is not an owner of.
- ID: 18a4783c-866b-4cc7-a460-3d5e5662c884
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## Notes

The *Application.ReadWrite.OwnedBy* permission allows the same operations as *Application.ReadWrite.All* but only on applications and service principals that the calling app is an owner of.

The *Application.ReadWrite.OwnedBy* permission allows an app to call `GET /applications` and `GET /servicePrincipals` endpoints to list all applications and service principals in the tenant. This scope of access has been allowed for the permission.

## APIs (244)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications` | v1.0, beta | Application | Application |  | Get-MgApplication, Get-MgBetaApplication |
| POST | `/applications` | v1.0, beta | Application | Application |  | New-MgApplication, New-MgBetaApplication |
| GET | `/applications(appId='{id}')` | v1.0, beta | Application | Application |  | Get-MgApplicationByAppId, Get-MgApplicationByUniqueName, Get-MgBetaApplicationByAppId, Get-MgBetaApplicationByUniqueName |
| PATCH | `/applications(appId='{id}')` | v1.0, beta | Application | Application |  | Update-MgApplicationByAppId, Update-MgApplicationByUniqueName, Update-MgBetaApplicationByAppId, Update-MgBetaApplicationByUniqueName |
| DELETE | `/applications(appId='{id}')` | v1.0, beta | Application | Application |  | Remove-MgApplicationByAppId, Remove-MgApplicationByUniqueName, Remove-MgBetaApplicationByAppId, Remove-MgBetaApplicationByUniqueName |
| POST | `/applications(appId='{id}')/addKey` | v1.0, beta | Application | Application |  |  |
| POST | `/applications(appId='{id}')/addPassword` | v1.0, beta | Application | Application |  |  |
| GET | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application |  | Application.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application | Application |  |  |
| GET | `/applications(appId='{id}')/extensionProperties/{id}` | v1.0, beta | Application |  | Application.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/extensionProperties/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials` | v1.0, beta | Application | Application |  |  |
| POST | `/applications(appId='{id}')/federatedIdentityCredentials` | v1.0, beta | Application | Application |  |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials(name='{id}')` | v1.0, beta | Application | Application |  |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | v1.0, beta | Application | Application |  |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/applications(appId='{id}')/owners` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications(appId='{id}')/owners/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/applications(appId='{id}')/owners/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/applications(appId='{id}')/removeKey` | v1.0, beta | Application | Application |  |  |
| POST | `/applications(appId='{id}')/removePassword` | v1.0, beta | Application | Application |  |  |
| GET | `/applications(appId='{id}')/tokenIssuancePolicies` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications(appId='{id}')/tokenIssuancePolicies/{id}/$ref` | v1.0 | Application | Application |  |  |
| POST | `/applications(appId='{id}')/tokenIssuancePolicies/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/applications(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/applications(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/applications(appid={id})/extendlifecycle` | beta | Application | Application |  |  |
| PUT | `/applications(appid={id})/logo` | beta | Application | Application |  |  |
| POST | `/applications(appid={id})/owners` | beta | Application | Application |  |  |
| DELETE | `/applications(appid={id})/owners/{id}` | beta | Application | Application |  |  |
| POST | `/applications(appid={id})/repair` | beta | Application | Application |  |  |
| GET | `/applications(appid={id})/sponsors` | beta | Application | Application |  |  |
| POST | `/applications(appid={id})/sponsors` | beta | Application | Application |  |  |
| DELETE | `/applications(appid={id})/sponsors/{id}` | beta | Application | Application |  |  |
| POST | `/applications(appid={id})/tokenissuancepolicies` | beta | Application | Application |  |  |
| DELETE | `/applications(appid={id})/tokenissuancepolicies/{id}` | beta | Application | Application |  |  |
| POST | `/applications(appid={id})/tokenlifetimepolicies` | beta | Application | Application |  |  |
| DELETE | `/applications(appid={id})/tokenlifetimepolicies/{id}` | beta | Application | Application |  |  |
| PATCH | `/applications(uniqueName='{id}')` | v1.0, beta | Application | Application |  | Update-MgApplicationByAppId, Update-MgApplicationByUniqueName, Update-MgBetaApplicationByAppId, Update-MgBetaApplicationByUniqueName |
| GET | `/applications/{id}` | v1.0, beta | Application | Application |  | Get-MgApplication, Get-MgBetaApplication |
| PATCH | `/applications/{id}` | v1.0, beta | Application | Application |  | Update-MgApplication, Update-MgBetaApplication |
| DELETE | `/applications/{id}` | v1.0, beta | Application | Application |  | Remove-MgApplication, Remove-MgBetaApplication |
| POST | `/applications/{id}/addKey` | v1.0, beta | Application | Application |  | Add-MgApplicationKey, Add-MgBetaApplicationKey |
| POST | `/applications/{id}/addPassword` | v1.0, beta | Application | Application |  | Add-MgApplicationPassword, Add-MgBetaApplicationPassword |
| POST | `/applications/{id}/extendlifecycle` | v1.0, beta | Application | Application |  |  |
| GET | `/applications/{id}/extensionProperties` | v1.0, beta | Application | Application |  | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| POST | `/applications/{id}/extensionProperties` | v1.0, beta | Application | Application |  | New-MgApplicationExtensionProperty, New-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/extensionProperties/{id}` | v1.0, beta | Application | Application |  | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| DELETE | `/applications/{id}/extensionProperties/{id}` | v1.0, beta | Application | Application |  | Remove-MgApplicationExtensionProperty, Remove-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/federatedIdentityCredentials` | v1.0, beta | Application | Application |  | Get-MgApplicationFederatedIdentityCredential, Get-MgBetaApplicationFederatedIdentityCredential |
| POST | `/applications/{id}/federatedIdentityCredentials` | v1.0, beta | Application | Application |  | New-MgApplicationFederatedIdentityCredential, New-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/federatedIdentityCredentials(name='{id}')` | v1.0, beta | Application | Application |  | Update-MgApplicationFederatedIdentityCredentialByName, Update-MgBetaApplicationFederatedIdentityCredentialByName |
| GET | `/applications/{id}/federatedIdentityCredentials/{id}` | v1.0, beta | Application | Application |  | Get-MgApplicationFederatedIdentityCredential, Get-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/federatedIdentityCredentials/{id}` | v1.0, beta | Application | Application |  | Update-MgApplicationFederatedIdentityCredential, Update-MgBetaApplicationFederatedIdentityCredential |
| DELETE | `/applications/{id}/federatedIdentityCredentials/{id}` | v1.0, beta | Application | Application |  | Remove-MgApplicationFederatedIdentityCredential, Remove-MgBetaApplicationFederatedIdentityCredential |
| PUT | `/applications/{id}/logo` | v1.0, beta | Application | Application |  | Set-MgApplicationLogo, Set-MgBetaApplicationLogo |
| GET | `/applications/{id}/onPremisesPublishing` | v1.0, beta | Application | Application |  |  |
| PATCH | `/applications/{id}/onPremisesPublishing` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/onPremisesPublishing` | v1.0, beta | Application | Application |  |  |
| GET | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments` | beta | Application | Application |  |  |
| POST | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments` | beta | Application | Application |  |  |
| GET | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments/{id}` | beta | Application | Application |  |  |
| PATCH | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments/{id}` | beta | Application | Application |  |  |
| DELETE | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments/{id}` | beta | Application | Application |  |  |
| GET | `/applications/{id}/owners` | v1.0, beta | Application | Application |  | Get-MgApplicationOwner, Get-MgBetaApplicationOwner |
| POST | `/applications/{id}/owners` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/owners/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/owners/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgApplicationOwnerDirectoryObjectByRef, Remove-MgBetaApplicationOwnerDirectoryObjectByRef |
| POST | `/applications/{id}/owners/$ref` | v1.0, beta | Application | Application |  | New-MgApplicationOwnerByRef, New-MgBetaApplicationOwnerByRef |
| DELETE | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}/perResourceAllowedScopes/{id}` | v1.0, beta | Application | Application |  |  |
| POST | `/applications/{id}/removeKey` | v1.0, beta | Application | Application |  | Remove-MgApplicationKey, Remove-MgBetaApplicationKey |
| POST | `/applications/{id}/removePassword` | v1.0, beta | Application | Application |  | Remove-MgApplicationPassword, Remove-MgBetaApplicationPassword |
| POST | `/applications/{id}/repair` | v1.0, beta | Application | Application |  |  |
| GET | `/applications/{id}/sponsors` | v1.0, beta | Application | Application |  |  |
| POST | `/applications/{id}/sponsors` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/sponsors/{id}` | v1.0, beta | Application | Application |  |  |
| POST | `/applications/{id}/synchronization/acquireAccessToken` | v1.0, beta | Application | Application |  | Get-MgApplicationSynchronizationAccessToken, Get-MgBetaApplicationSynchronizationAccessToken |
| GET | `/applications/{id}/synchronization/templates` | beta | Application | Application |  | Get-MgBetaApplicationSynchronizationTemplate |
| GET | `/applications/{id}/synchronization/templates/{id}` | beta | Application | Application |  | Get-MgBetaApplicationSynchronizationTemplate |
| PATCH | `/applications/{id}/synchronization/templates/{id}` | beta | Application | Application |  | Update-MgBetaApplicationSynchronizationTemplate |
| GET | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application | Application |  | Get-MgApplicationSynchronizationTemplateSchema, Get-MgBetaApplicationSynchronizationTemplateSchema |
| PUT | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application | Application |  | Remove-MgApplicationSynchronizationTemplateSchema, Remove-MgBetaApplicationSynchronizationTemplateSchema |
| GET | `/applications/{id}/synchronization/templates/{id}/schema/filterOperators` | v1.0, beta | Application | Application |  | Invoke-MgFilterApplicationSynchronizationTemplateSchemaOperator, Invoke-MgBetaFilterApplicationSynchronizationTemplateSchemaOperator |
| GET | `/applications/{id}/synchronization/templates/{id}/schema/functions` | v1.0, beta | Application | Application |  | Invoke-MgFunctionApplicationSynchronizationTemplateSchema, Invoke-MgBetaFunctionApplicationSynchronizationTemplateSchema |
| POST | `/applications/{id}/tokenissuancepolicies` | v1.0, beta | Application | Application |  |  |
| GET | `/applications/{id}/tokenIssuancePolicies` | v1.0, beta | Application | Application |  | Get-MgApplicationTokenIssuancePolicy, Get-MgBetaApplicationTokenIssuancePolicy |
| DELETE | `/applications/{id}/tokenissuancepolicies/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/tokenIssuancePolicies/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgApplicationTokenIssuancePolicyTokenIssuancePolicyByRef, Remove-MgBetaApplicationTokenIssuancePolicyTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenIssuancePolicies/$ref` | v1.0, beta | Application | Application |  | New-MgApplicationTokenIssuancePolicyByRef, New-MgBetaApplicationTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenlifetimepolicies` | v1.0, beta | Application | Application |  |  |
| GET | `/applications/{id}/tokenLifetimePolicies` | v1.0, beta | Application | Application |  | Get-MgApplicationTokenLifetimePolicy, Get-MgBetaApplicationTokenLifetimePolicy |
| DELETE | `/applications/{id}/tokenlifetimepolicies/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/applications/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgApplicationTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaApplicationTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/applications/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application | Application |  | New-MgApplicationTokenLifetimePolicyByRef, New-MgBetaApplicationTokenLifetimePolicyByRef |
| GET | `/applications/delta` | v1.0, beta | Application | Application |  | Get-MgApplicationDelta, Get-MgBetaApplicationDelta |
| POST | `/applicationTemplates/{id}/instantiate` | v1.0, beta | Application | Application |  | Invoke-MgInstantiateApplicationTemplate, Invoke-MgBetaInstantiateApplicationTemplate |
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Application |  |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application |  |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| GET | `/servicePrincipals` | v1.0, beta | Application | Application |  | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| POST | `/servicePrincipals` | v1.0, beta | Application | Application |  | New-MgServicePrincipal, New-MgBetaServicePrincipal |
| GET | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalByAppId, Get-MgBetaServicePrincipalByAppId |
| PATCH | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application | Application |  | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| DELETE | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalByAppId, Remove-MgBetaServicePrincipalByAppId |
| POST | `/servicePrincipals(appId='{id}')/addKey` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals(appId='{id}')/addPassword` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals(appId='{id}')/addTokenSigningCertificate` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0 | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0 | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/claimsMappingPolicies` | v1.0 | Application | Application |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals(appId='{id}')/createdObjects` | v1.0 | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/delegatedPermissionClassifications` | v1.0 | Application |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/getPasswordSingleSignOnCredentials` | beta | Application | Application |  |  |
| GET | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies` | v1.0 | Application | Application |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals(appId='{id}')/memberOf` | v1.0 | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/ownedObjects` | v1.0 | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/owners` | v1.0 | Application |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/owners/{id}/$ref` | v1.0 | Application | Application |  |  |
| POST | `/servicePrincipals(appId='{id}')/owners/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | v1.0, beta | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application |  | Application.Read.All (Application) |  |
| PATCH | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | beta | Application |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}/$ref` | beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/removeKey` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals(appId='{id}')/removePassword` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application | Application |  |  |
| PATCH | `/servicePrincipals(appId='appId')` | v1.0, beta | Application | Application |  | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| POST | `/serviceprincipals(appid={id})/claimsmappingpolicies` | beta | Application | Application |  |  |
| DELETE | `/serviceprincipals(appid={id})/claimsmappingpolicies/{id}` | beta | Application | Application |  |  |
| POST | `/serviceprincipals(appid={id})/extendlifecycle` | beta | Application |  |  |  |
| POST | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies` | beta | Application | Application |  |  |
| DELETE | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies/{id}` | beta | Application | Application |  |  |
| GET | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals(appid={id})/owners` | beta | Application | Application |  |  |
| DELETE | `/serviceprincipals(appid={id})/owners/{id}` | beta | Application | Application |  |  |
| POST | `/serviceprincipals(appid={id})/permanentDelete` | beta | Application | Application |  |  |
| GET | `/serviceprincipals(appid={id})/sponsors` | beta | Application |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals(appid={id})/sponsors` | beta | Application | Application |  |  |
| DELETE | `/serviceprincipals(appid={id})/sponsors/{id}` | beta | Application | Application |  |  |
| POST | `/serviceprincipals(appid={id})/tokenlifetimepolicies` | beta | Application | Application |  |  |
| DELETE | `/serviceprincipals(appid={id})/tokenlifetimepolicies/{id}` | beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}` | v1.0, beta | Application | Application |  | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| PATCH | `/servicePrincipals/{id}` | v1.0, beta | Application | Application |  | Update-MgServicePrincipal, Update-MgBetaServicePrincipal |
| DELETE | `/servicePrincipals/{id}` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipal, Remove-MgBetaServicePrincipal |
| POST | `/serviceprincipals/{id}/addKey` | v1.0, beta | Application | Application |  | Add-MgServicePrincipalKey |
| POST | `/servicePrincipals/{id}/addPassword` | v1.0, beta | Application | Application |  | Add-MgServicePrincipalPassword |
| POST | `/servicePrincipals/{id}/addTokenSigningCertificate` | v1.0, beta | Application | Application |  | Add-MgServicePrincipalTokenSigningCertificate, Add-MgBetaServicePrincipalTokenSigningCertificate |
| GET | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignedTo, Get-MgBetaServicePrincipalAppRoleAssignedTo |
| GET | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/claimsmappingpolicies` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/claimsMappingPolicies` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalClaimMappingPolicy, Get-MgBetaServicePrincipalClaimMappingPolicy |
| DELETE | `/serviceprincipals/{id}/claimsmappingpolicies/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef, Remove-MgBetaServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef |
| POST | `/servicePrincipals/{id}/claimsMappingPolicies/$ref` | v1.0, beta | Application | Application |  | New-MgServicePrincipalClaimMappingPolicyByRef, New-MgBetaServicePrincipalClaimMappingPolicyByRef |
| GET | `/servicePrincipals/{id}/createdObjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalCreatedObject, Get-MgBetaServicePrincipalCreatedObject |
| GET | `/servicePrincipals/{id}/delegatedPermissionClassifications` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalDelegatedPermissionClassification, Get-MgBetaServicePrincipalDelegatedPermissionClassification |
| POST | `/serviceprincipals/{id}/extendlifecycle` | v1.0, beta | Application |  |  |  |
| POST | `/servicePrincipals/{id}/getPasswordSingleSignOnCredentials` | beta | Application | Application |  | Get-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| POST | `/serviceprincipals/{id}/homerealmdiscoverypolicies` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalHomeRealmDiscoveryPolicy, Get-MgBetaServicePrincipalHomeRealmDiscoveryPolicy |
| DELETE | `/serviceprincipals/{id}/homerealmdiscoverypolicies/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef, Remove-MgBetaServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef |
| POST | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application | Application |  | New-MgServicePrincipalHomeRealmDiscoveryPolicyByRef, New-MgBetaServicePrincipalHomeRealmDiscoveryPolicyByRef |
| GET | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/memberOf` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberOf, Get-MgBetaServicePrincipalMemberOf |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/ownedObjects` | v1.0 | Application |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/ownedObjects` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalOwnedObject, Get-MgBetaServicePrincipalOwnedObject |
| POST | `/serviceprincipals/{id}/owners` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/owners` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalOwner, Get-MgBetaServicePrincipalOwner |
| DELETE | `/serviceprincipals/{id}/owners/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/serviceprincipals/{id}/owners/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalOwnerDirectoryObjectByRef, Remove-MgBetaServicePrincipalOwnerDirectoryObjectByRef |
| POST | `/servicePrincipals/{id}/owners/$ref` | v1.0, beta | Application | Application |  | New-MgServicePrincipalOwnerByRef, New-MgBetaServicePrincipalOwnerByRef |
| POST | `/serviceprincipals/{id}/permanentDelete` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfiguration, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| POST | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | New-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, New-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Update-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Update-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Remove-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| POST | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | New-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, New-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/targetdevicegroups/{id}` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Remove-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application |  | Application.Read.All (Application) | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Update-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Update-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}/$ref` | v1.0, beta | Application |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| POST | `/serviceprincipals/{id}/removeKey` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalKey |
| POST | `/servicePrincipals/{id}/removePassword` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalPassword |
| GET | `/serviceprincipals/{id}/sponsors` | v1.0, beta | Application |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals/{id}/sponsors` | v1.0, beta | Application | Application |  |  |
| DELETE | `/serviceprincipals/{id}/sponsors/{id}` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals/{id}/synchronization/acquireAccessToken` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalSynchronizationAccessToken, Get-MgBetaServicePrincipalSynchronizationAccessToken |
| PATCH | `/serviceprincipals/{id}/synchronization/connectivityparameters` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/synchronization/jobs/` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalSynchronizationJob, Get-MgBetaServicePrincipalSynchronizationJob |
| POST | `/servicePrincipals/{id}/synchronization/jobs/` | v1.0, beta | Application | Application |  | New-MgServicePrincipalSynchronizationJob, New-MgBetaServicePrincipalSynchronizationJob |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalSynchronizationJob, Get-MgBetaServicePrincipalSynchronizationJob |
| DELETE | `/servicePrincipals/{id}/synchronization/jobs/{id}/` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalSynchronizationJob, Remove-MgBetaServicePrincipalSynchronizationJob |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/pause` | v1.0, beta | Application | Application |  | Suspend-MgServicePrincipalSynchronizationJob, Suspend-MgBetaServicePrincipalSynchronizationJob |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/provisionOnDemand` | v1.0, beta | Application | Application |  | New-MgServicePrincipalSynchronizationJobOnDemand, New-MgBetaServicePrincipalSynchronizationJobOnDemand |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/restart` | v1.0, beta | Application | Application |  | Restart-MgServicePrincipalSynchronizationJob, Restart-MgBetaServicePrincipalSynchronizationJob |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalSynchronizationJobSchema, Get-MgBetaServicePrincipalSynchronizationJobSchema |
| PUT | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalSynchronizationJobSchema, Remove-MgBetaServicePrincipalSynchronizationJobSchema |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema/directories/{id}/discover` | v1.0, beta | Application | Application |  | Find-MgServicePrincipalSynchronizationJobSchemaDirectory, Find-MgBetaServicePrincipalSynchronizationJobSchemaDirectory |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema/filterOperators` | v1.0, beta | Application | Application |  | Invoke-MgFilterServicePrincipalSynchronizationJobSchemaOperator, Invoke-MgBetaFilterServicePrincipalSynchronizationJobSchemaOperator |
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema/functions` | v1.0, beta | Application | Application |  | Invoke-MgFunctionServicePrincipalSynchronizationJobSchema, Invoke-MgBetaFunctionServicePrincipalSynchronizationJobSchema |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/schema/parseExpression` | v1.0, beta | Application | Application |  | Invoke-MgParseServicePrincipalSynchronizationJobSchemaExpression, Invoke-MgBetaParseServicePrincipalSynchronizationJobSchemaExpression |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/start` | v1.0, beta | Application | Application |  | Start-MgServicePrincipalSynchronizationJob, Start-MgBetaServicePrincipalSynchronizationJob |
| POST | `/serviceprincipals/{id}/synchronization/jobs/{id}/validateconnectivity` | v1.0, beta | Application | Application |  |  |
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/validateCredentials` | v1.0, beta | Application | Application |  | Test-MgServicePrincipalSynchronizationJobCredential, Test-MgBetaServicePrincipalSynchronizationJobCredential |
| PUT | `/servicePrincipals/{id}/synchronization/secrets` | v1.0, beta | Application | Application |  | Set-MgServicePrincipalSynchronizationSecret, Set-MgBetaServicePrincipalSynchronizationSecret |
| GET | `/servicePrincipals/{id}/synchronization/templates` | beta | Application | Application |  | Get-MgBetaServicePrincipalSynchronizationTemplate |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}` | beta | Application | Application |  | Get-MgBetaServicePrincipalSynchronizationTemplate |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalSynchronizationTemplateSchema, Get-MgBetaServicePrincipalSynchronizationTemplateSchema |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema/filterOperators` | v1.0, beta | Application | Application |  | Invoke-MgFilterServicePrincipalSynchronizationTemplateSchemaOperator, Invoke-MgBetaFilterServicePrincipalSynchronizationTemplateSchemaOperator |
| GET | `/servicePrincipals/{id}/synchronization/templates/{id}/schema/functions` | v1.0, beta | Application | Application |  | Invoke-MgFunctionServicePrincipalSynchronizationTemplateSchema, Invoke-MgBetaFunctionServicePrincipalSynchronizationTemplateSchema |
| POST | `/servicePrincipals/{id}/synchronization/templates/{id}/schema/parseExpression` | v1.0, beta | Application | Application |  | Invoke-MgParseServicePrincipalSynchronizationTemplateSchemaExpression, Invoke-MgBetaParseServicePrincipalSynchronizationTemplateSchemaExpression |
| POST | `/serviceprincipals/{id}/tokenlifetimepolicies` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/tokenLifetimePolicies` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalTokenLifetimePolicy, Get-MgBetaServicePrincipalTokenLifetimePolicy |
| DELETE | `/serviceprincipals/{id}/tokenlifetimepolicies/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/servicePrincipals/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application | Application |  | New-MgServicePrincipalTokenLifetimePolicyByRef, New-MgBetaServicePrincipalTokenLifetimePolicyByRef |
| GET | `/servicePrincipals/delta` | v1.0, beta | Application | Application |  | Get-MgServicePrincipalDelta, Get-MgBetaServicePrincipalDelta |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/inheritedAppRoleAssignments` | beta | Application |  | Application.Read.All (Application) |  |
| GET | `/serviceTreeAttributionServices` | beta | Application | Application |  |  |
| GET | `applications/{id}/synchronization/templates` | v1.0 | Application | Application |  |  |
| GET | `applications/{id}/synchronization/templates/{id}` | v1.0 | Application | Application |  |  |
| PATCH | `applications/{id}/synchronization/templates/{id}` | v1.0 | Application | Application |  |  |
| GET | `servicePrincipals/{id}/synchronization/templates` | v1.0 | Application | Application |  |  |
| GET | `servicePrincipals/{id}/synchronization/templates/{id}` | v1.0 | Application | Application |  |  |

## Data it exposes

- [addIn](https://learn.microsoft.com/graph/api/resources/addin?view=graph-rest-1.0)
- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [allowedTenantsAudience](https://learn.microsoft.com/graph/api/resources/allowedtenantsaudience?view=graph-rest-1.0)
- [apiApplication](https://learn.microsoft.com/graph/api/resources/apiapplication?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [applicationServicePrincipal](https://learn.microsoft.com/graph/api/resources/applicationserviceprincipal?view=graph-rest-1.0)
- [applicationTemplate](https://learn.microsoft.com/graph/api/resources/applicationtemplate?view=graph-rest-1.0)
- [appRole](https://learn.microsoft.com/graph/api/resources/approle?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [approvedClientApp](https://learn.microsoft.com/graph/api/resources/approvedclientapp?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [claimsMappingPolicy](https://learn.microsoft.com/graph/api/resources/claimsmappingpolicy?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [delegatedPermissionClassification](https://learn.microsoft.com/graph/api/resources/delegatedpermissionclassification?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [extensionproperty](https://learn.microsoft.com/graph/api/resources/extensionproperty?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [federatedIdentityExpression](https://learn.microsoft.com/graph/api/resources/federatedidentityexpression?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [homeRealmDiscoveryPolicy](https://learn.microsoft.com/graph/api/resources/homerealmdiscoverypolicy?view=graph-rest-1.0)
- [informationalUrl](https://learn.microsoft.com/graph/api/resources/informationalurl?view=graph-rest-1.0)
- [ipApplicationSegment](https://learn.microsoft.com/graph/api/resources/ipapplicationsegment?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [onPremisesPublishing](https://learn.microsoft.com/graph/api/resources/onpremisespublishing?view=graph-rest-1.0)
- [parentalControlSettings](https://learn.microsoft.com/graph/api/resources/parentalcontrolsettings?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
- [passwordSingleSignOnCredentialSet](https://learn.microsoft.com/graph/api/resources/passwordsinglesignoncredentialset?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [publicClientApplication](https://learn.microsoft.com/graph/api/resources/publicclientapplication?view=graph-rest-1.0)
- [remoteDesktopSecurityConfiguration](https://learn.microsoft.com/graph/api/resources/remotedesktopsecurityconfiguration?view=graph-rest-1.0)
- [requiredResourceAccess](https://learn.microsoft.com/graph/api/resources/requiredresourceaccess?view=graph-rest-1.0)
- [samlSingleSignOnSettings](https://learn.microsoft.com/graph/api/resources/samlsinglesignonsettings?view=graph-rest-1.0)
- [selfSignedCertificate](https://learn.microsoft.com/graph/api/resources/selfsignedcertificate?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [signInAudienceRestrictionsBase](https://learn.microsoft.com/graph/api/resources/signinaudiencerestrictionsbase?view=graph-rest-1.0)
- [spaApplication](https://learn.microsoft.com/graph/api/resources/spaapplication?view=graph-rest-1.0)
- [attributeDefinition](https://learn.microsoft.com/graph/api/resources/synchronization-attributedefinition?view=graph-rest-1.0)
- [attributeMappingFunctionSchema](https://learn.microsoft.com/graph/api/resources/synchronization-attributemappingfunctionschema?view=graph-rest-1.0)
- [attributeMappingSource](https://learn.microsoft.com/graph/api/resources/synchronization-attributemappingsource?view=graph-rest-1.0)
- [directoryDefinition](https://learn.microsoft.com/graph/api/resources/synchronization-directorydefinition?view=graph-rest-1.0)
- [expressionInputObject](https://learn.microsoft.com/graph/api/resources/synchronization-expressioninputobject?view=graph-rest-1.0)
- [filter](https://learn.microsoft.com/graph/api/resources/synchronization-filter?view=graph-rest-1.0)
- [filterOperatorSchema](https://learn.microsoft.com/graph/api/resources/synchronization-filteroperatorschema?view=graph-rest-1.0)
- [parseExpressionResponse](https://learn.microsoft.com/graph/api/resources/synchronization-parseexpressionresponse?view=graph-rest-1.0)
- [synchronization](https://learn.microsoft.com/graph/api/resources/synchronization-synchronization?view=graph-rest-1.0)
- [synchronizationJob](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-1.0)
- [synchronizationJobApplicationParameters](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjobapplicationparameters?view=graph-rest-1.0)
- [synchronizationJobRestartCriteria](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjobrestartcriteria?view=graph-rest-1.0)
- [synchronizationSchema](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationschema?view=graph-rest-1.0)
- [synchronizationSecretKeyStringValuePair](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationsecretkeystringvaluepair?view=graph-rest-1.0)
- [synchronizationTemplate](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationtemplate?view=graph-rest-1.0)
- [targetDeviceGroup](https://learn.microsoft.com/graph/api/resources/targetdevicegroup?view=graph-rest-1.0)
- [tokenIssuancePolicy](https://learn.microsoft.com/graph/api/resources/tokenissuancepolicy?view=graph-rest-1.0)
- [tokenLifetimePolicy](https://learn.microsoft.com/graph/api/resources/tokenlifetimepolicy?view=graph-rest-1.0)
- [unrestrictedAudience](https://learn.microsoft.com/graph/api/resources/unrestrictedaudience?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [webApplication](https://learn.microsoft.com/graph/api/resources/webapplication?view=graph-rest-1.0)
- [windowsApplication](https://learn.microsoft.com/graph/api/resources/windowsapplication?view=graph-rest-1.0)
