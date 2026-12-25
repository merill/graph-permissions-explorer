# Application.ReadWrite.All

> Allows the app to create, read, update and delete applications and service principals on behalf of the signed-in user. Allows management of app role assignments, except those exposed by Microsoft Graph. Does not allow management of delegated permission grants.

Source: https://graphpermissions.merill.net/permission/Application.ReadWrite.All.html
Last changed: 2026-12-16 (6 APIs added)
Data checked: 2026-12-25

## Permission types

### Application

- Display name: Read and write all applications
- Description: Allows the app to create, read, update and delete applications and service principals without a signed-in user. Allows management of app role assignments, except those exposed by Microsoft Graph. Does not allow management of delegated permission grants.
- ID: 1bfefb4e-e0b5-418b-a88f-73c46d2cc8e9
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write applications
- Description: Allows the app to create, read, update and delete applications and service principals on behalf of the signed-in user. Allows management of app role assignments, except those exposed by Microsoft Graph. Does not allow management of delegated permission grants.
- ID: bdfbf15f-ee85-4955-8675-146e8e5296b5
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## Notes

Permissions that allow managing credentials, such as *Application.ReadWrite.All*, allow an application to act as other entities, and use the privileges they were granted. Use caution when granting any of these permissions.

## APIs (313)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/serviceTreeConfiguration/validate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgApplication, Get-MgBetaApplication |
| POST | `/applications` | v1.0, beta | Application, Delegated | Delegated | AppRegistration.Create (Application) | New-MgApplication, New-MgBetaApplication |
| GET | `/applications(appId='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgApplicationByAppId, Get-MgApplicationByUniqueName, Get-MgBetaApplicationByAppId, Get-MgBetaApplicationByUniqueName |
| PATCH | `/applications(appId='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgApplicationByAppId, Update-MgApplicationByUniqueName, Update-MgBetaApplicationByAppId, Update-MgBetaApplicationByUniqueName |
| DELETE | `/applications(appId='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplicationByAppId, Remove-MgApplicationByUniqueName, Remove-MgBetaApplicationByAppId, Remove-MgBetaApplicationByUniqueName |
| POST | `/applications(appId='{id}')/addKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appId='{id}')/addPassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications(appId='{id}')/extensionProperties/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/extensionProperties/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications(appId='{id}')/federatedIdentityCredentials` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials(name='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications(appId='{id}')/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/owners/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appId='{id}')/owners/$ref` | v1.0, beta | Application, Delegated | Delegated | Directory.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/removeKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appId='{id}')/removePassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appId='{id}')/setVerifiedPublisher` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/applications(appId='{id}')/tokenIssuancePolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/tokenIssuancePolicies/{id}/$ref` | v1.0 | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/tokenIssuancePolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| GET | `/applications(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/unsetVerifiedPublisher` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/applications(appid={id})/allowedipranges` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| PATCH | `/applications(appid={id})/allowedipranges` | beta | Application, Delegated |  |  |  |
| DELETE | `/applications(appid={id})/allowedipranges` | beta | Application, Delegated |  |  |  |
| POST | `/applications(appid={id})/extendlifecycle` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications(appid={id})/federatedidentitycredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/applications(appid={id})/logo` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appid={id})/owners` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications(appid={id})/owners/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appid={id})/repair` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications(appid={id})/sponsors` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/applications(appid={id})/sponsors` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications(appid={id})/sponsors/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appid={id})/tokenissuancepolicies` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications(appid={id})/tokenlifetimepolicies` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| PATCH | `/applications(uniqueName='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgApplicationByAppId, Update-MgApplicationByUniqueName, Update-MgBetaApplicationByAppId, Update-MgBetaApplicationByUniqueName |
| GET | `/applications/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgApplication, Get-MgBetaApplication |
| PATCH | `/applications/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgApplication, Update-MgBetaApplication |
| DELETE | `/applications/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplication, Remove-MgBetaApplication |
| POST | `/applications/{id}/addKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Add-MgApplicationKey, Add-MgBetaApplicationKey |
| POST | `/applications/{id}/addPassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Add-MgApplicationPassword, Add-MgBetaApplicationPassword |
| GET | `/applications/{id}/allowedipranges` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| PATCH | `/applications/{id}/allowedipranges` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/allowedipranges` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/resourceSchema` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema/environmentAttributes` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/applications/{id}/authorization/resourceSchema/environmentAttributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/resourceSchema/environmentAttributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema/ingest` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema/principalAttributes` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/applications/{id}/authorization/resourceSchema/principalAttributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/resourceSchema/principalAttributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema/resources` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/applications/{id}/authorization/resourceSchema/resources/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/resourceSchema/resources/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema/resources/{id}/actions` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/applications/{id}/authorization/resourceSchema/resources/{id}/actions/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/resourceSchema/resources/{id}/actions/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema/resources/{id}/attributes` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/applications/{id}/authorization/resourceSchema/resources/{id}/attributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/resourceSchema/resources/{id}/attributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/resourceSchema/resources/{id}/parents` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/resourceSchema/resources/{id}/parents/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/roleDefinitions` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/applications/{id}/authorization/roleDefinitions/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/roleDefinitions/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/authorization/roleDefinitions/{id}/inheritsPermissionsFrom` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/roleDefinitions/{id}/inheritsPermissionsFrom` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/applications/{id}/authorization/roleDefinitions/{id}/inheritsPermissionsFrom/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/extendlifecycle` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}/extensionProperties` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| POST | `/applications/{id}/extensionProperties` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | New-MgApplicationExtensionProperty, New-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/extensionProperties/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| DELETE | `/applications/{id}/extensionProperties/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplicationExtensionProperty, Remove-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/federatedIdentityCredentials` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgApplicationFederatedIdentityCredential, Get-MgBetaApplicationFederatedIdentityCredential |
| POST | `/applications/{id}/federatedIdentityCredentials` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | New-MgApplicationFederatedIdentityCredential, New-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/federatedIdentityCredentials(name='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgApplicationFederatedIdentityCredentialByName, Update-MgBetaApplicationFederatedIdentityCredentialByName |
| GET | `/applications/{id}/federatedIdentityCredentials/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgApplicationFederatedIdentityCredential, Get-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/federatedIdentityCredentials/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgApplicationFederatedIdentityCredential, Update-MgBetaApplicationFederatedIdentityCredential |
| DELETE | `/applications/{id}/federatedIdentityCredentials/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplicationFederatedIdentityCredential, Remove-MgBetaApplicationFederatedIdentityCredential |
| PUT | `/applications/{id}/logo` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Set-MgApplicationLogo, Set-MgBetaApplicationLogo |
| DELETE | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/sponsors/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/sponsors/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/onPremisesPublishing` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/{id}/onPremisesPublishing` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/onPremisesPublishing` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplicationOwner, Get-MgBetaApplicationOwner |
| POST | `/applications/{id}/owners` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/owners/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/owners/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplicationOwnerDirectoryObjectByRef, Remove-MgBetaApplicationOwnerDirectoryObjectByRef |
| POST | `/applications/{id}/owners/$ref` | v1.0, beta | Application, Delegated | Delegated | Directory.Read.All (Application) | New-MgApplicationOwnerByRef, New-MgBetaApplicationOwnerByRef |
| POST | `/applications/{id}/pairwisebrokerembeddedappconfig` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}/perResourceAllowedScopes` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}/perResourceAllowedScopes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}/perResourceAllowedScopes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}/perResourceAllowedScopes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/removeKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplicationKey, Remove-MgBetaApplicationKey |
| POST | `/applications/{id}/removePassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgApplicationPassword, Remove-MgBetaApplicationPassword |
| POST | `/applications/{id}/repair` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications/{id}/setVerifiedPublisher` | v1.0, beta | Delegated | Delegated |  | Set-MgApplicationVerifiedPublisher, Set-MgBetaApplicationVerifiedPublisher |
| GET | `/applications/{id}/sponsors` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/applications/{id}/sponsors` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/sponsors/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications/{id}/tokenissuancepolicies` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}/tokenIssuancePolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Get-MgApplicationTokenIssuancePolicy, Get-MgBetaApplicationTokenIssuancePolicy |
| DELETE | `/applications/{id}/tokenissuancepolicies/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/tokenIssuancePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Remove-MgApplicationTokenIssuancePolicyTokenIssuancePolicyByRef, Remove-MgBetaApplicationTokenIssuancePolicyTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenIssuancePolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | New-MgApplicationTokenIssuancePolicyByRef, New-MgBetaApplicationTokenIssuancePolicyByRef |
| POST | `/applications/{id}/tokenlifetimepolicies` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Get-MgApplicationTokenLifetimePolicy, Get-MgBetaApplicationTokenLifetimePolicy |
| DELETE | `/applications/{id}/tokenlifetimepolicies/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/applications/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Remove-MgApplicationTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaApplicationTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/applications/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | New-MgApplicationTokenLifetimePolicyByRef, New-MgBetaApplicationTokenLifetimePolicyByRef |
| POST | `/applications/{id}/unsetVerifiedPublisher` | v1.0, beta | Delegated | Delegated |  | Clear-MgApplicationVerifiedPublisher, Clear-MgBetaApplicationVerifiedPublisher |
| GET | `/applications/delta` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Directory.Read.All (Delegated) | Get-MgApplicationDelta, Get-MgBetaApplicationDelta |
| POST | `/applications/validatepartner` | beta | Delegated |  | Application.Read.All (Delegated) |  |
| POST | `/applicationTemplates/{id}/instantiate` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Invoke-MgInstantiateApplicationTemplate, Invoke-MgBetaInstantiateApplicationTemplate |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Delegated | Delegated |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| DELETE | `/directoryObjects/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgDirectoryObject, Remove-MgBetaDirectoryObject |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated | Delegated | Group-NestingSupport.ReadWrite.All (Application) | Update-MgGroup, Update-MgBetaGroup |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| POST | `/groups/{id}/deletePasswordSingleSignOnCredentials` | beta | Delegated |  | Directory.AccessAsUser.All (Delegated) | Remove-MgBetaGroupPasswordSingleSignOnCredential |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| POST | `/groups/{id}/getPasswordSingleSignOnCredentials` | beta | Delegated |  | Directory.AccessAsUser.All (Delegated) | Get-MgBetaGroupPasswordSingleSignOnCredential |
| POST | `/groups/{id}/members/$ref` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.ReadWrite.Directory (Application) | New-MgGroupMemberByRef, New-MgBetaGroupMemberByRef |
| POST | `/identityGovernance/entitlementManagement/accessPackageResourceRequests` | beta | Application |  | EntitlementManagement.ReadWrite.All (Application) | New-MgBetaEntitlementManagementAccessPackageResourceRequest |
| POST | `/identityGovernance/entitlementManagement/resourceRequests` | v1.0 | Application |  | EntitlementManagement.ReadWrite.All (Application) | New-MgEntitlementManagementResourceRequest |
| POST | `/me/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/me/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| POST | `/schemaExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSchemaExtension, New-MgBetaSchemaExtension |
| PATCH | `/schemaExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSchemaExtension, Update-MgBetaSchemaExtension |
| DELETE | `/schemaExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSchemaExtension, Remove-MgBetaSchemaExtension |
| GET | `/servicePrincipals` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| POST | `/servicePrincipals` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | New-MgServicePrincipal, New-MgBetaServicePrincipal |
| GET | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgServicePrincipalByAppId, Get-MgBetaServicePrincipalByAppId |
| PATCH | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| DELETE | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgServicePrincipalByAppId, Remove-MgBetaServicePrincipalByAppId |
| POST | `/servicePrincipals(appId='{id}')/addKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/addPassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/addTokenSigningCertificate` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/appRoleAssignedTo/{id}` | v1.0 | Application, Delegated |  | AppRoleAssignment.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/appRoleAssignments/{id}` | v1.0 | Application, Delegated |  | AppRoleAssignment.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/claimsMappingPolicies` | v1.0 | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/claimsMappingPolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/createdObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/createPasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/deletePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/getPasswordSingleSignOnCredentials` | beta | Application, Delegated | Delegated | Directory.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies` | v1.0 | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/memberOf` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/ownedObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/owners` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/owners/{id}/$ref` | v1.0 | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/owners/$ref` | v1.0, beta | Application, Delegated | Delegated | Directory.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| PATCH | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/$ref` | beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| PATCH | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}/$ref` | beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/removeKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/removePassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/transitiveMemberOf` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/updatePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/servicePrincipals(appId='appId')` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| POST | `/serviceprincipals(appid={id})/claimsmappingpolicies` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/claimsmappingpolicies/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/extendlifecycle` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/homerealmdiscoverypolicies/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals(appid={id})/owners` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/owners/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/permanentDelete` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/serviceprincipals(appid={id})/sponsors` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals(appid={id})/sponsors` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/sponsors/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals(appid={id})/tokenlifetimepolicies` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals(appid={id})/tokenlifetimepolicies/{id}` | beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.Read.All (Application) | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| PATCH | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Update-MgServicePrincipal, Update-MgBetaServicePrincipal |
| DELETE | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgServicePrincipal, Remove-MgBetaServicePrincipal |
| POST | `/serviceprincipals/{id}/addKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Add-MgServicePrincipalKey |
| POST | `/servicePrincipals/{id}/addPassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Add-MgServicePrincipalPassword |
| POST | `/servicePrincipals/{id}/addTokenSigningCertificate` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Add-MgServicePrincipalTokenSigningCertificate, Add-MgBetaServicePrincipalTokenSigningCertificate |
| GET | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignedTo, Get-MgBetaServicePrincipalAppRoleAssignedTo |
| POST | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0 | Application, Delegated |  | Application.Read.All (Application) | New-MgServicePrincipalAppRoleAssignedTo |
| DELETE | `/servicePrincipals/{id}/appRoleAssignedTo/{id}` | v1.0, beta | Application, Delegated |  | AppRoleAssignment.ReadWrite.All (Application) | Remove-MgServicePrincipalAppRoleAssignedTo, Remove-MgBetaServicePrincipalAppRoleAssignedTo |
| GET | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | New-MgServicePrincipalAppRoleAssignment, New-MgBetaServicePrincipalAppRoleAssignment |
| DELETE | `/servicePrincipals/{id}/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated |  | AppRoleAssignment.ReadWrite.All (Application) | Remove-MgServicePrincipalAppRoleAssignment, Remove-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/authorization` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/serviceprincipals/{id}/authorization/elevateToUserAccessAdministrator` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/claimsmappingpolicies` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/claimsMappingPolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Get-MgServicePrincipalClaimMappingPolicy, Get-MgBetaServicePrincipalClaimMappingPolicy |
| DELETE | `/serviceprincipals/{id}/claimsmappingpolicies/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/claimsMappingPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Remove-MgServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef, Remove-MgBetaServicePrincipalClaimMappingPolicyClaimMappingPolicyByRef |
| POST | `/servicePrincipals/{id}/claimsMappingPolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | New-MgServicePrincipalClaimMappingPolicyByRef, New-MgBetaServicePrincipalClaimMappingPolicyByRef |
| GET | `/servicePrincipals/{id}/createdObjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalCreatedObject, Get-MgBetaServicePrincipalCreatedObject |
| POST | `/servicePrincipals/{id}/createPasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| POST | `/servicePrincipals/{id}/deletePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| POST | `/serviceprincipals/{id}/extendlifecycle` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| POST | `/servicePrincipals/{id}/getPasswordSingleSignOnCredentials` | beta | Application, Delegated | Delegated | Directory.Read.All (Application) | Get-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| POST | `/serviceprincipals/{id}/homerealmdiscoverypolicies` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Get-MgServicePrincipalHomeRealmDiscoveryPolicy, Get-MgBetaServicePrincipalHomeRealmDiscoveryPolicy |
| DELETE | `/serviceprincipals/{id}/homerealmdiscoverypolicies/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Remove-MgServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef, Remove-MgBetaServicePrincipalHomeRealmDiscoveryPolicyHomeRealmDiscoveryPolicyByRef |
| POST | `/servicePrincipals/{id}/homeRealmDiscoveryPolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | New-MgServicePrincipalHomeRealmDiscoveryPolicyByRef, New-MgBetaServicePrincipalHomeRealmDiscoveryPolicyByRef |
| GET | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/memberOf` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberOf, Get-MgBetaServicePrincipalMemberOf |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/ownedObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/ownedObjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalOwnedObject, Get-MgBetaServicePrincipalOwnedObject |
| POST | `/serviceprincipals/{id}/owners` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalOwner, Get-MgBetaServicePrincipalOwner |
| DELETE | `/serviceprincipals/{id}/owners/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals/{id}/owners/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgServicePrincipalOwnerDirectoryObjectByRef, Remove-MgBetaServicePrincipalOwnerDirectoryObjectByRef |
| POST | `/servicePrincipals/{id}/owners/$ref` | v1.0, beta | Application, Delegated | Delegated | Directory.Read.All (Application) | New-MgServicePrincipalOwnerByRef, New-MgBetaServicePrincipalOwnerByRef |
| POST | `/serviceprincipals/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/permissionGrantPreApprovalPolicies/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals/{id}/permissionGrantPreApprovalPolicies/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Remove-MgServicePrincipalRemoteDesktopSecurityConfiguration, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfiguration, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Update-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration, Update-MgServicePrincipalRemoteDesktopSecurityConfiguration |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/$ref` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| POST | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | New-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, New-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Update-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Update-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Remove-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| POST | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | New-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, New-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/targetdevicegroups/{id}` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Remove-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Update-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Update-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}/$ref` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
| POST | `/serviceprincipals/{id}/removeKey` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgServicePrincipalKey |
| POST | `/servicePrincipals/{id}/removePassword` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Remove-MgServicePrincipalPassword |
| GET | `/serviceprincipals/{id}/sponsors` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals/{id}/sponsors` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/serviceprincipals/{id}/sponsors/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/serviceprincipals/{id}/tokenlifetimepolicies` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/tokenLifetimePolicies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Get-MgServicePrincipalTokenLifetimePolicy, Get-MgBetaServicePrincipalTokenLifetimePolicy |
| DELETE | `/serviceprincipals/{id}/tokenlifetimepolicies/{id}` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/servicePrincipals/{id}/tokenLifetimePolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Remove-MgServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef, Remove-MgBetaServicePrincipalTokenLifetimePolicyTokenLifetimePolicyByRef |
| POST | `/servicePrincipals/{id}/tokenLifetimePolicies/$ref` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | New-MgServicePrincipalTokenLifetimePolicyByRef, New-MgBetaServicePrincipalTokenLifetimePolicyByRef |
| GET | `/servicePrincipals/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalTransitiveMemberOf, Get-MgBetaServicePrincipalTransitiveMemberOf |
| POST | `/servicePrincipals/{id}/updatePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| GET | `/servicePrincipals/delta` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Directory.Read.All (Delegated) | Get-MgServicePrincipalDelta, Get-MgBetaServicePrincipalDelta |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/inheritedAppRoleAssignments` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/serviceTreeAttributionServices` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/users/{id}/deletePasswordSingleSignOnCredentials` | beta | Delegated |  | Directory.AccessAsUser.All (Delegated) | Remove-MgBetaUserPasswordSingleSignOnCredential |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| POST | `/users/{id}/getPasswordSingleSignOnCredentials` | beta | Delegated |  | Directory.AccessAsUser.All (Delegated) | Get-MgBetaUserPasswordSingleSignOnCredential |

## Data it exposes

- [accessPackageResource](https://learn.microsoft.com/graph/api/resources/accesspackageresource?view=graph-rest-1.0)
- [accessPackageResourceRequest](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerequest?view=graph-rest-1.0)
- [accessPackageResourceRole](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerole?view=graph-rest-1.0)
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
- [credential](https://learn.microsoft.com/graph/api/resources/credential?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [extensionproperty](https://learn.microsoft.com/graph/api/resources/extensionproperty?view=graph-rest-1.0)
- [extensionSchemaProperty](https://learn.microsoft.com/graph/api/resources/extensionschemaproperty?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [federatedIdentityExpression](https://learn.microsoft.com/graph/api/resources/federatedidentityexpression?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [homeRealmDiscoveryPolicy](https://learn.microsoft.com/graph/api/resources/homerealmdiscoverypolicy?view=graph-rest-1.0)
- [informationalUrl](https://learn.microsoft.com/graph/api/resources/informationalurl?view=graph-rest-1.0)
- [ipApplicationSegment](https://learn.microsoft.com/graph/api/resources/ipapplicationsegment?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [onPremisesPublishing](https://learn.microsoft.com/graph/api/resources/onpremisespublishing?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [parentalControlSettings](https://learn.microsoft.com/graph/api/resources/parentalcontrolsettings?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
- [passwordSingleSignOnCredentialSet](https://learn.microsoft.com/graph/api/resources/passwordsinglesignoncredentialset?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [permissionGrantPreApprovalPolicy](https://learn.microsoft.com/graph/api/resources/permissiongrantpreapprovalpolicy?view=graph-rest-1.0)
- [publicClientApplication](https://learn.microsoft.com/graph/api/resources/publicclientapplication?view=graph-rest-1.0)
- [remoteDesktopSecurityConfiguration](https://learn.microsoft.com/graph/api/resources/remotedesktopsecurityconfiguration?view=graph-rest-1.0)
- [requiredResourceAccess](https://learn.microsoft.com/graph/api/resources/requiredresourceaccess?view=graph-rest-1.0)
- [samlSingleSignOnSettings](https://learn.microsoft.com/graph/api/resources/samlsinglesignonsettings?view=graph-rest-1.0)
- [schemaextension](https://learn.microsoft.com/graph/api/resources/schemaextension?view=graph-rest-1.0)
- [selfSignedCertificate](https://learn.microsoft.com/graph/api/resources/selfsignedcertificate?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [signInAudienceRestrictionsBase](https://learn.microsoft.com/graph/api/resources/signinaudiencerestrictionsbase?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [spaApplication](https://learn.microsoft.com/graph/api/resources/spaapplication?view=graph-rest-1.0)
- [targetDeviceGroup](https://learn.microsoft.com/graph/api/resources/targetdevicegroup?view=graph-rest-1.0)
- [tokenIssuancePolicy](https://learn.microsoft.com/graph/api/resources/tokenissuancepolicy?view=graph-rest-1.0)
- [tokenLifetimePolicy](https://learn.microsoft.com/graph/api/resources/tokenlifetimepolicy?view=graph-rest-1.0)
- [unrestrictedAudience](https://learn.microsoft.com/graph/api/resources/unrestrictedaudience?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [webApplication](https://learn.microsoft.com/graph/api/resources/webapplication?view=graph-rest-1.0)
- [windowsApplication](https://learn.microsoft.com/graph/api/resources/windowsapplication?view=graph-rest-1.0)
