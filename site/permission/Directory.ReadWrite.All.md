# Directory.ReadWrite.All

> Allows the app to read and write data in your organization's directory, such as users, and groups.  It does not allow the app to delete users or groups, or reset user passwords.

Source: https://graphpermissions.merill.net/permission/Directory.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write directory data
- Description: Allows the app to read and write data in your organization's directory, such as users, and groups, without a signed-in user.  Does not allow user or group deletion.
- ID: 19dbc75e-c2e2-444c-a770-ec69d8559fc7
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write directory data
- Description: Allows the app to read and write data in your organization's directory, such as users, and groups.  It does not allow the app to delete users or groups, or reset user passwords.
- ID: c5366453-9fb0-48a5-a156-24f0c49a4b84
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## Notes

> [!CAUTION]
> Directory permissions grant broad access to directory (Microsoft Entra ID) resources such as [user](https://docs.microsoft.com/graph/api/resources/user), [group](https://docs.microsoft.com/graph/api/resources/group), and [device](https://docs.microsoft.com/graph/api/resources/device) in an organization. Whenever possible, choose permissions specific to these resources and avoid using directory permissions.
> 
> Directory permissions might be deprecated in the future.

Before December 3rd, 2020, when the application permission *Directory.ReadWrite.All* was granted, the [Directory Writers](https://docs.microsoft.com/entra/identity/role-based-access-control/permissions-reference#directory-writers) directory role was also assigned. This directory role isn't removed automatically when the associated application permissions are revoked. To remove an application's access to read or write to the directory, customers must also remove any directory roles that were granted to the application.

A service update disabling this behavior began rolling out on December 3rd, 2020. Deployment to all customers completed on January 11, 2021. Directory roles are no longer automatically assigned when application permissions are granted.

## APIs (496)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| PATCH | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| POST | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| PATCH | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| DELETE | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| PUT | `/admin/cloudLicensing/allotments/{id}/assignments/{id}/allotment/$ref` | beta | Application, Delegated |  |  |  |
| PUT | `/admin/cloudLicensing/allotments/{id}/assignments/{id}/assignedTo/$ref` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/owner` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/source` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/waitingMembers` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotments/{id}/waitingMembers/{id}` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotmentSources` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}/allotments` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}/defaultAllotment` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}/owner` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| POST | `/admin/cloudLicensing/allotmentSources/{id}/split` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignmentErrors` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/assignmentErrors/{id}` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/assignmentErrors/{id}/assignedTo` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/assignmentErrors/{id}/usageRight` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| POST | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| PATCH | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| DELETE | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| PUT | `/admin/cloudLicensing/assignments/{id}/allotment/$ref` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/assignedTo` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| PUT | `/admin/cloudLicensing/assignments/{id}/assignedTo/$ref` | beta | Application, Delegated |  |  |  |
| GET | `/administrativeUnits` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgBetaAdministrativeUnit |
| GET | `/administrativeUnits/{id}` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgBetaAdministrativeUnit |
| POST | `/administrativeunits/{id}/members` | beta | Application, Delegated |  | AdministrativeUnit.ReadWrite.All (Application) | New-MgBetaAdministrativeUnitMember |
| GET | `/administrativeUnits/{id}/members` | beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgBetaAdministrativeUnitMember |
| GET | `/administrativeUnits/{id}/members/{id}` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) |  |
| GET | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgBetaAdministrativeUnitMemberByRef |
| POST | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated |  | Group.Create (Application), AdministrativeUnit.Read.All (Delegated) | New-MgBetaAdministrativeUnitMemberByRef |
| GET | `/administrativeUnits/{id}/scopedRoleMembers` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/administrativeUnits/{id}/scopedRoleMembers/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/administrativeUnits/delta` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgBetaAdministrativeUnitDelta |
| GET | `/appCatalogs/teamsApps` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | Get-MgAppCatalogTeamApp, Get-MgBetaAppCatalogTeamApp |
| POST | `/appCatalogs/teamsApps` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | New-MgAppCatalogTeamApp, New-MgBetaAppCatalogTeamApp |
| DELETE | `/appCatalogs/teamsApps/{id}` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | Remove-MgAppCatalogTeamApp, Remove-MgBetaAppCatalogTeamApp |
| POST | `/appCatalogs/teamsApps/{id}/appDefinitions` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | New-MgAppCatalogTeamAppDefinition, New-MgBetaAppCatalogTeamAppDefinition |
| DELETE | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | Remove-MgAppCatalogTeamAppDefinition, Remove-MgBetaAppCatalogTeamAppDefinition |
| GET | `/applications` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgApplication, Get-MgBetaApplication |
| GET | `/applications(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplicationByAppId, Get-MgApplicationByUniqueName, Get-MgBetaApplicationByAppId, Get-MgBetaApplicationByUniqueName |
| POST | `/applications(appId='{id}')/addKey` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/applications(appId='{id}')/addPassword` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| GET | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| DELETE | `/applications(appId='{id}')/extensionProperties/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/applications(appId='{id}')/federatedIdentityCredentials` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Create (Delegated) |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials(name='{id}')` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.ReadWrite.All (Delegated) |  |
| PATCH | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.AddRemoveCreds.All (Delegated) |  |
| DELETE | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.DeleteRestore.All (Delegated) |  |
| GET | `/applications(appId='{id}')/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/applications(appId='{id}')/owners/{id}/$ref` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/applications(appId='{id}')/owners/$ref` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/removeKey` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/applications(appId='{id}')/removePassword` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/applications(appid={id})/owners` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| DELETE | `/applications(appid={id})/owners/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| GET | `/applications/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplication, Get-MgBetaApplication |
| POST | `/applications/{id}/addKey` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Add-MgApplicationKey, Add-MgBetaApplicationKey |
| POST | `/applications/{id}/addPassword` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Add-MgApplicationPassword, Add-MgBetaApplicationPassword |
| PUT | `/applications/{id}/connectorgroup` | beta | Delegated | Delegated |  |  |
| PUT | `/applications/{id}/connectorGroup/$ref` | beta | Delegated | Delegated |  | Set-MgBetaApplicationConnectorGroupByRef |
| GET | `/applications/{id}/extensionProperties` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| POST | `/applications/{id}/extensionProperties` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | New-MgApplicationExtensionProperty, New-MgBetaApplicationExtensionProperty |
| DELETE | `/applications/{id}/extensionProperties/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Remove-MgApplicationExtensionProperty, Remove-MgBetaApplicationExtensionProperty |
| POST | `/applications/{id}/federatedIdentityCredentials` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Create (Delegated) | New-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/federatedIdentityCredentials(name='{id}')` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.ReadWrite.All (Delegated) | Update-MgBetaApplicationFederatedIdentityCredentialByName |
| PATCH | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.AddRemoveCreds.All (Delegated) | Update-MgBetaApplicationFederatedIdentityCredential |
| DELETE | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.DeleteRestore.All (Delegated) | Remove-MgBetaApplicationFederatedIdentityCredential |
| PATCH | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions/{id}` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.ReadWrite.All (Application) |  |
| GET | `/applications/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplicationOwner, Get-MgBetaApplicationOwner |
| POST | `/applications/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| DELETE | `/applications/{id}/owners/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| DELETE | `/applications/{id}/owners/{id}/$ref` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Remove-MgApplicationOwnerDirectoryObjectByRef, Remove-MgBetaApplicationOwnerDirectoryObjectByRef |
| POST | `/applications/{id}/owners/$ref` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | New-MgApplicationOwnerByRef, New-MgBetaApplicationOwnerByRef |
| POST | `/applications/{id}/removeKey` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Remove-MgApplicationKey, Remove-MgBetaApplicationKey |
| POST | `/applications/{id}/removePassword` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Remove-MgApplicationPassword, Remove-MgBetaApplicationPassword |
| GET | `/applications/delta` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Directory.Read.All (Delegated) | Get-MgApplicationDelta, Get-MgBetaApplicationDelta |
| POST | `/applicationTemplates/{id}/instantiate` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Invoke-MgInstantiateApplicationTemplate, Invoke-MgBetaInstantiateApplicationTemplate |
| GET | `/contacts` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContact, Get-MgBetaContact |
| GET | `/contacts/{id}` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContact, Get-MgBetaContact |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| GET | `/contacts/{id}/directReports` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactDirectReport, Get-MgBetaContactDirectReport |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| GET | `/contacts/{id}/manager` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactManager, Get-MgBetaContactManager |
| GET | `/contacts/{id}/memberOf` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactMemberOf, Get-MgBetaContactMemberOf |
| POST | `/contacts/{id}/retryServiceProvisioning` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Invoke-MgRetryContactServiceProvisioning, Invoke-MgBetaRetryContactServiceProvisioning |
| GET | `/contacts/delta` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactDelta, Get-MgBetaContactDelta |
| GET | `/contracts` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgContract, Get-MgBetaContract |
| GET | `/contracts/{id}` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgContract, Get-MgBetaContract |
| GET | `/devices` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDevice, Get-MgBetaDevice |
| GET | `/devices(deviceId='{id}')` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceByDeviceId, Get-MgBetaDeviceByDeviceId |
| PATCH | `/devices(deviceId='{id}')` | v1.0, beta | Application |  | Device.ReadWrite.All (Application) | Update-MgDeviceByDeviceId, Update-MgBetaDeviceByDeviceId |
| GET | `/devices(deviceId='{id}')/memberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/registeredOwners` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/registeredUsers` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/usageRights` | beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices/{id}` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDevice, Get-MgBetaDevice |
| PATCH | `/devices/{id}` | v1.0, beta | Application |  | Device.ReadWrite.All (Application) | Update-MgDevice, Update-MgBetaDevice |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| POST | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| PATCH | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| PUT | `/devices/{id}/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Application, Delegated |  |  |  |
| PUT | `/devices/{id}/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/devices/{id}/cloudLicensing/assignments/reprocessAssignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/devices/{id}/cloudLicensing/usageRights` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/memberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceMemberOf, Get-MgBetaDeviceMemberOf |
| GET | `/devices/{id}/registeredOwners` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceRegisteredOwner, Get-MgBetaDeviceRegisteredOwner |
| GET | `/devices/{id}/registeredUsers` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceRegisteredUser, Get-MgBetaDeviceRegisteredUser |
| GET | `/devices/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceTransitiveMemberOf, Get-MgBetaDeviceTransitiveMemberOf |
| GET | `/devices/{id}/usageRights` | beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgBetaDeviceUsageRights |
| GET | `/directory/administrativeUnits` | v1.0, beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| GET | `/directory/administrativeUnits/{id}` | v1.0, beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| POST | `/directory/administrativeunits/{id}/members` | v1.0, beta | Application, Delegated |  | Group.Create (Application), AdministrativeUnit.ReadWrite.All (Delegated) | New-MgDirectoryAdministrativeUnitMember, New-MgBetaDirectoryAdministrativeUnitMember |
| GET | `/directory/administrativeUnits/{id}/members` | v1.0 | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgDirectoryAdministrativeUnitMember |
| GET | `/directory/administrativeUnits/{id}/members/{id}` | v1.0 | Application, Delegated |  | AdministrativeUnit.Read.All (Application) |  |
| GET | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgDirectoryAdministrativeUnitMemberByRef |
| POST | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated |  | Group.Create (Application), AdministrativeUnit.Read.All (Delegated) | New-MgDirectoryAdministrativeUnitMemberByRef |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers/{id}` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| DELETE | `/directory/templates/deviceTemplates/{id}/owners/{id}/$ref` | beta | Application, Delegated |  | DeviceTemplate.ReadWrite.All (Application) |  |
| POST | `/directory/templates/deviceTemplates/{id}/owners/$ref` | beta | Application, Delegated |  | DeviceTemplate.ReadWrite.All (Application) |  |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/validateProperties` | v1.0, beta | Application, Delegated |  | Group.Read.All (Application) | Test-MgDirectoryObjectProperty, Test-MgBetaDirectoryObjectProperty |
| GET | `/directoryRoles` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| GET | `/directoryRoles(roleTemplateId='{id}')` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgDirectoryRoleByRoleTemplateId, Get-MgBetaDirectoryRoleByRoleTemplateId |
| GET | `/directoryRoles(roleTemplateId='{id}')/members` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/directoryRoles(roleTemplateId='{id}')/scopedMembers` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/directoryRoles/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| GET | `/directoryRoles/{id}/members` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleMember, Get-MgBetaDirectoryRoleMember |
| GET | `/directoryroles/{id}/scopedMembers` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleScopedMember, Get-MgBetaDirectoryRoleScopedMember |
| GET | `/directoryRoles/delta` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleDelta, Get-MgBetaDirectoryRoleDelta |
| GET | `/directoryRoleTemplates` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| GET | `/directoryRoleTemplates/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| GET | `/directorySettingTemplates` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySettingTemplate |
| GET | `/directorySettingTemplates/{id}` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySettingTemplate |
| GET | `/group/{id}/settings` | beta | Application |  | GroupSettings.ReadWrite.All (Application) |  |
| GET | `/groupLifecyclePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupLifecyclePolicy, Get-MgBetaGroupLifecyclePolicy |
| POST | `/groupLifecyclePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgGroupLifecyclePolicy, New-MgBetaGroupLifecyclePolicy |
| GET | `/groupLifecyclePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupLifecyclePolicy, Get-MgBetaGroupLifecyclePolicy |
| PATCH | `/groupLifecyclePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroupLifecyclePolicy, Update-MgBetaGroupLifecyclePolicy |
| DELETE | `/groupLifecyclePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupLifecyclePolicy, Remove-MgBetaGroupLifecyclePolicy |
| POST | `/groupLifecyclePolicies/{id}/addGroup` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgGroupToLifecyclePolicy, Add-MgBetaGroupToLifecyclePolicy |
| POST | `/groupLifecyclePolicies/{id}/removeGroup` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupFromLifecyclePolicy, Remove-MgBetaGroupFromLifecyclePolicy |
| POST | `/groupLifecyclePolicies/renewGroup` | beta | Application, Delegated |  | Group.ReadWrite.All (Application) | Invoke-MgBetaRenewGroupLifecyclePolicy |
| GET | `/groups` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| POST | `/groups` | v1.0, beta | Application, Delegated |  | Group.Create (Application), Group.ReadWrite.All (Delegated) | New-MgGroup, New-MgBetaGroup |
| PATCH | `/groups(uniqueName='uniqueName')` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) | Update-MgGroupByUniqueName, Update-MgBetaGroupByUniqueName |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application), Device.Read.All (Delegated) | Update-MgGroup, Update-MgBetaGroup |
| GET | `/groups/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgGroupAppRoleAssignment, Get-MgBetaGroupAppRoleAssignment |
| POST | `/groups/{id}/assignLicense` | v1.0, beta | Application, Delegated |  | LicenseAssignment.ReadWrite.All (Application) | Set-MgGroupLicense, Set-MgBetaGroupLicense |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| GET | `/groups/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| POST | `/groups/{id}/cloudLicensing/assignments` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| PATCH | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| DELETE | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| PUT | `/groups/{id}/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| PUT | `/groups/{id}/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application) |  |
| POST | `/groups/{id}/cloudLicensing/assignments/reprocessAssignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) |  |
| POST | `/groups/{id}/deletePasswordSingleSignOnCredentials` | beta | Delegated |  | Directory.AccessAsUser.All (Delegated) | Remove-MgBetaGroupPasswordSingleSignOnCredential |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| POST | `/groups/{id}/getPasswordSingleSignOnCredentials` | beta | Delegated |  | Directory.AccessAsUser.All (Delegated) | Get-MgBetaGroupPasswordSingleSignOnCredential |
| GET | `/groups/{id}/groupLifecyclePolicies` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgGroupLifecyclePolicyByGroup, Get-MgBetaGroupLifecyclePolicyByGroup |
| GET | `/groups/{id}/memberOf` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberOf, Get-MgBetaGroupMemberOf |
| DELETE | `/groups/{id}/members/{id}` | v1.0, beta | Application, Delegated |  | GroupMember.ReadWrite.All (Application) |  |
| DELETE | `/groups/{id}/members/{id}/$ref` | v1.0, beta | Application, Delegated |  | GroupMember.ReadWrite.All (Application) | Remove-MgGroupMemberDirectoryObjectByRef, Remove-MgBetaGroupMemberDirectoryObjectByRef |
| POST | `/groups/{id}/owners` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) |  |
| DELETE | `/groups/{id}/owners/{id}` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) |  |
| DELETE | `/groups/{id}/owners/{id}/$ref` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) | Remove-MgGroupOwnerDirectoryObjectByRef, Remove-MgBetaGroupOwnerDirectoryObjectByRef |
| POST | `/groups/{id}/owners/$ref` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) | New-MgGroupOwnerByRef, New-MgBetaGroupOwnerByRef |
| POST | `/groups/{id}/renew` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) | Invoke-MgRenewGroup, Invoke-MgBetaRenewGroup |
| POST | `/groups/{id}/retryServiceProvisioning` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) | Invoke-MgRetryGroupServiceProvisioning, Invoke-MgBetaRetryGroupServiceProvisioning |
| GET | `/groups/{id}/settings` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| POST | `/groups/{id}/settings` | v1.0, beta | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) | New-MgGroupSetting, New-MgBetaGroupSetting |
| GET | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| PATCH | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) | Update-MgGroupSetting, Update-MgBetaGroupSetting |
| DELETE | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) | Remove-MgGroupSetting, Remove-MgBetaGroupSetting |
| GET | `/groups/{id}/sponsorOf` | v1.0, beta | Application, Delegated |  | Group.Read.All (Application) |  |
| PUT | `/groups/{id}/team` | v1.0, beta | Application, Delegated |  | Group.ReadWrite.All (Application) | Set-MgGroupTeam, Set-MgBetaGroupTeam |
| GET | `/groups/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupTransitiveMemberOf, Get-MgBetaGroupTransitiveMemberOf |
| GET | `/groups/delta` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroupDelta, Get-MgBetaGroupDelta |
| GET | `/groups/dynamicMembershipProcessingStatus(state={id},dynamicMembershipPriority={id})` | beta | Application, Delegated |  | GroupMember.Read.All (Application) |  |
| GET | `/groupSettings` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| POST | `/groupSettings` | v1.0 | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) |  |
| GET | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| PATCH | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) |  |
| DELETE | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) |  |
| GET | `/groupSettingTemplates` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSettingTemplateGroupSettingTemplate |
| GET | `/groupSettingTemplates/{id}` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSettingTemplateGroupSettingTemplate |
| POST | `/invitations` | v1.0, beta | Application, Delegated |  | User.Invite.All (Application) | New-MgInvitation, New-MgBetaInvitation |
| GET | `/me` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| PATCH | `/me` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application), User.ReadWrite (Delegated) | Update-MgUser, Update-MgBetaUser |
| POST | `/me/checkmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/me/cloudLicensing/assignmentErrors` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignmentErrors/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| POST | `/me/cloudLicensing/assignments` | beta | Application, Delegated |  | AgentIdUser.ReadWrite.All (Application), User.ReadWrite (Delegated) |  |
| PUT | `/me/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Delegated |  | User.ReadWrite (Delegated) |  |
| PUT | `/me/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Delegated |  | User.ReadWrite (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/me/createdObjects` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/me/directReports` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| POST | `/me/getmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| POST | `/me/invalidateAllRefreshTokens` | beta | Delegated |  | User.RevokeSessions.All (Delegated) | Invoke-MgBetaInvalidateAllUserRefreshToken |
| GET | `/me/joinedTeams` | v1.0, beta | Delegated |  | Team.ReadBasic.All (Delegated) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/me/licenseDetails` | v1.0, beta | Delegated |  | LicenseAssignment.Read.All (Delegated) | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/me/manager` | v1.0, beta | Delegated |  | User.Read.All (Delegated) | Get-MgUserManager, Get-MgBetaUserManager |
| GET | `/me/memberOf` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application), User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/ownedDevices` | v1.0 | Delegated |  | User.Read (Delegated) | Get-MgUserOwnedDevice |
| GET | `/me/ownedObjects` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/me/registeredDevices` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserRegisteredDevice, Get-MgBetaUserRegisteredDevice |
| POST | `/me/revokeSignInSessions` | v1.0, beta | Delegated |  | User.RevokeSessions.All (Delegated) | Revoke-MgUserSignInSession, Revoke-MgBetaUserSignInSession |
| GET | `/me/scopedRoleMemberOf` | beta | Delegated |  | Directory.Read.All (Delegated) | Get-MgBetaUserScopedRoleMemberOf |
| GET | `/me/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| GET | `/oauth2PermissionGrants` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgOauth2PermissionGrant, Get-MgBetaOauth2PermissionGrant |
| POST | `/oauth2PermissionGrants` | v1.0, beta | Application, Delegated |  | DelegatedPermissionGrant.ReadWrite.All (Application) | New-MgOauth2PermissionGrant, New-MgBetaOauth2PermissionGrant |
| GET | `/oauth2PermissionGrants/{id}` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgOauth2PermissionGrant, Get-MgBetaOauth2PermissionGrant |
| PATCH | `/oauth2PermissionGrants/{id}` | v1.0, beta | Application, Delegated |  | DelegatedPermissionGrant.ReadWrite.All (Application) | Update-MgOauth2PermissionGrant, Update-MgBetaOauth2PermissionGrant |
| DELETE | `/oAuth2PermissionGrants/{id}` | v1.0, beta | Application, Delegated |  | DelegatedPermissionGrant.ReadWrite.All (Application) | Remove-MgOauth2PermissionGrant, Remove-MgBetaOauth2PermissionGrant |
| GET | `/oauth2PermissionGrants/delta` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgOauth2PermissionGrantDelta, Get-MgBetaOauth2PermissionGrantDelta |
| GET | `/onPremisesPublishingProfiles/{id}/` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfile |
| PATCH | `/onpremisespublishingprofiles/{id}/agentgroups` | beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) |  |
| GET | `/onPremisesPublishingProfiles/{id}/agentGroups` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgentGroup |
| POST | `/onPremisesPublishingProfiles/{id}/agentGroups` | beta | Delegated | Delegated |  | New-MgBetaOnPremisePublishingProfileAgentGroup |
| GET | `/onpremisespublishingprofiles/{id}/agentgroups/{id}` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgentGroup |
| DELETE | `/onpremisespublishingprofiles/{id}/agentgroups/{id}` | beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | Remove-MgBetaOnPremisePublishingProfileAgentGroup |
| PATCH | `/onPremisesPublishingProfiles/{id}/agentGroups/{id}` | beta | Delegated | Delegated |  | Update-MgBetaOnPremisePublishingProfileAgentGroup |
| POST | `/onpremisespublishingprofiles/{id}/agentgroups/{id}/agents` | beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | New-MgBetaOnPremisePublishingProfileAgentGroupAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents/{id}` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgent |
| DELETE | `/onPremisesPublishingProfiles/{id}/agents/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaOnPremisePublishingProfileAgent |
| GET | `/onPremisesPublishingProfiles/{id}/agents/{id}?$expand=agentGroups` | beta | Delegated |  | Policy.Read.HybridAuthentication (Delegated) | Get-MgBetaOnPremisePublishingProfileAgent |
| POST | `/onpremisespublishingprofiles/{id}/agents/{id}/agentgroups` | beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) |  |
| DELETE | `/onpremisespublishingprofiles/{id}/agents/{id}/agentgroups/{id}` | beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) |  |
| DELETE | `/onPremisesPublishingProfiles/{id}/agents/{id}/agentGroups/{id}/$ref` | beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) |  |
| POST | `/onPremisesPublishingProfiles/{id}/agents/{id}/agentGroups/$ref` | beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) |  |
| PATCH | `/onPremisesPublishingProfiles/{id}/hybridAgentUpdaterConfiguration` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups` | beta | Delegated | Delegated |  |  |
| POST | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups/{id}/applications` | beta | Delegated | Delegated |  |  |
| POST | `/onpremisespublishingprofiles/applicationproxy/connectorgroups/{id}/members` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups/{id}/members` | beta | Delegated | Delegated |  |  |
| POST | `/onPremisesPublishingProfiles/applicationProxy/connectorGroups/{id}/members/$ref` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/applicationProxy/connectors` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/applicationProxy/connectors/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/onpremisespublishingprofiles/applicationproxy/connectors/{id}/memberof` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/applicationProxy/connectors/{id}/memberOf` | beta | Delegated | Delegated |  |  |
| POST | `/onPremisesPublishingProfiles/applicationProxy/connectors/{id}/memberOf/$ref` | beta | Delegated | Delegated |  |  |
| GET | `/organization` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/policies/adminConsentRequestPolicy` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyAdminConsentRequestPolicy, Get-MgBetaPolicyAdminConsentRequestPolicy |
| PUT | `/policies/adminConsentRequestPolicy` | v1.0, beta | Application, Delegated |  | Policy.ReadWrite.ConsentRequest (Application) |  |
| GET | `/policies/featureRolloutPolicies` | v1.0, beta | Delegated | Delegated |  | Get-MgPolicyFeatureRolloutPolicy, Get-MgBetaPolicyFeatureRolloutPolicy |
| POST | `/policies/featureRolloutPolicies` | v1.0, beta | Delegated | Delegated |  | New-MgPolicyFeatureRolloutPolicy, New-MgBetaPolicyFeatureRolloutPolicy |
| GET | `/policies/featureRolloutPolicies/{id}` | v1.0, beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | Get-MgPolicyFeatureRolloutPolicy, Get-MgBetaPolicyFeatureRolloutPolicy |
| PATCH | `/policies/featureRolloutPolicies/{id}` | v1.0, beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | Update-MgPolicyFeatureRolloutPolicy, Update-MgBetaPolicyFeatureRolloutPolicy |
| DELETE | `/policies/featureRolloutPolicies/{id}` | v1.0, beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | Remove-MgPolicyFeatureRolloutPolicy, Remove-MgBetaPolicyFeatureRolloutPolicy |
| POST | `/policies/featurerolloutpolicies/{id}/appliesto` | v1.0, beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | New-MgPolicyFeatureRolloutPolicyApplyTo, New-MgBetaPolicyFeatureRolloutPolicyApplyTo |
| DELETE | `/policies/featurerolloutpolicies/{id}/appliesto/{id}` | v1.0, beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) |  |
| DELETE | `/policies/featureRolloutPolicies/{id}/appliesTo/{id}/$ref` | v1.0, beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | Remove-MgPolicyFeatureRolloutPolicyApplyToDirectoryObjectByRef, Remove-MgBetaPolicyFeatureRolloutPolicyApplyToDirectoryObjectByRef |
| POST | `/policies/featureRolloutPolicies/{id}/appliesTo/$ref` | v1.0, beta | Delegated |  | Policy.ReadWrite.HybridAuthentication (Delegated) | New-MgPolicyFeatureRolloutPolicyApplyToByRef, New-MgBetaPolicyFeatureRolloutPolicyApplyToByRef |
| POST | `/rolemanagement/cloudpc/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | New-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| PATCH | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Update-MgBetaRoleManagementCloudPcRoleDefinition |
| DELETE | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| POST | `/roleManagement/deviceManagement/roleDefinitions` | beta | Application, Delegated |  | RoleManagement.ReadWrite.Defender (Application) | New-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| PATCH | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Update-MgBetaRoleManagementDeviceManagementRoleDefinition |
| DELETE | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| POST | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application) | New-MgRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| PATCH | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application) | Update-MgRoleManagementDirectoryRoleDefinition |
| DELETE | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application) | Remove-MgRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/transitiveRoleAssignments?$filter=principalIdeq'{id}'` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryTransitiveRoleAssignment |
| GET | `/rolemanagement/exchange/roleassignments` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roleassignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| POST | `/schemaExtensions` | v1.0, beta | Application | Application |  | New-MgSchemaExtension, New-MgBetaSchemaExtension |
| PATCH | `/schemaExtensions/{id}` | v1.0, beta | Application | Application |  | Update-MgSchemaExtension, Update-MgBetaSchemaExtension |
| DELETE | `/schemaExtensions/{id}` | v1.0, beta | Application | Application |  | Remove-MgSchemaExtension, Remove-MgBetaSchemaExtension |
| GET | `/servicePrincipals` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| POST | `/servicePrincipals` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | New-MgServicePrincipal, New-MgBetaServicePrincipal |
| GET | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalByAppId, Get-MgBetaServicePrincipalByAppId |
| PATCH | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| DELETE | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Remove-MgServicePrincipalByAppId, Remove-MgBetaServicePrincipalByAppId |
| POST | `/servicePrincipals(appId='{id}')/addKey` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/servicePrincipals(appId='{id}')/addPassword` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/servicePrincipals(appId='{id}')/addTokenSigningCertificate` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/createdObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/createPasswordSingleSignOnCredentials` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/deletePasswordSingleSignOnCredentials` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/getPasswordSingleSignOnCredentials` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/memberOf` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/oauth2PermissionGrants` | v1.0 | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/ownedObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/owners` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/owners/{id}/$ref` | v1.0 | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/servicePrincipals(appId='{id}')/owners/$ref` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) |  |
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
| POST | `/servicePrincipals(appId='{id}')/removeKey` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| POST | `/servicePrincipals(appId='{id}')/removePassword` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| GET | `/servicePrincipals(appId='{id}')/transitiveMemberOf` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/updatePasswordSingleSignOnCredentials` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| PATCH | `/servicePrincipals(appId='appId')` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| GET | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/serviceprincipals(appid={id})/inheritedoauth2permissiongrants` | beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| POST | `/serviceprincipals(appid={id})/owners` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| DELETE | `/serviceprincipals(appid={id})/owners/{id}` | beta | Delegated |  | Application.ReadWrite.All (Delegated) |  |
| GET | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| PATCH | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Update-MgServicePrincipal, Update-MgBetaServicePrincipal |
| DELETE | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Remove-MgServicePrincipal, Remove-MgBetaServicePrincipal |
| POST | `/serviceprincipals/{id}/addKey` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Add-MgServicePrincipalKey |
| POST | `/servicePrincipals/{id}/addPassword` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Add-MgServicePrincipalPassword |
| POST | `/servicePrincipals/{id}/addTokenSigningCertificate` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Add-MgServicePrincipalTokenSigningCertificate, Add-MgBetaServicePrincipalTokenSigningCertificate |
| GET | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignedTo, Get-MgBetaServicePrincipalAppRoleAssignedTo |
| GET | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| GET | `/servicePrincipals/{id}/createdObjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalCreatedObject, Get-MgBetaServicePrincipalCreatedObject |
| POST | `/servicePrincipals/{id}/createPasswordSingleSignOnCredentials` | beta | Application, Delegated |  | Directory.Read.All (Application) | New-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| POST | `/servicePrincipals/{id}/deletePasswordSingleSignOnCredentials` | beta | Application, Delegated |  | Directory.Read.All (Application) | Remove-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| POST | `/servicePrincipals/{id}/getPasswordSingleSignOnCredentials` | beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| GET | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/serviceprincipals/{id}/inheritedoauth2permissiongrants` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/memberOf` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberOf, Get-MgBetaServicePrincipalMemberOf |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/ownedObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/oauth2PermissionGrants` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgServicePrincipalOauth2PermissionGrant, Get-MgBetaServicePrincipalOauth2PermissionGrant |
| GET | `/servicePrincipals/{id}/ownedObjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalOwnedObject, Get-MgBetaServicePrincipalOwnedObject |
| POST | `/serviceprincipals/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| GET | `/servicePrincipals/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalOwner, Get-MgBetaServicePrincipalOwner |
| DELETE | `/serviceprincipals/{id}/owners/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) |  |
| DELETE | `/serviceprincipals/{id}/owners/{id}/$ref` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Remove-MgServicePrincipalOwnerDirectoryObjectByRef, Remove-MgBetaServicePrincipalOwnerDirectoryObjectByRef |
| POST | `/servicePrincipals/{id}/owners/$ref` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | New-MgServicePrincipalOwnerByRef, New-MgBetaServicePrincipalOwnerByRef |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration` | v1.0, beta | Application, Delegated |  | Application-RemoteDesktopConfig.ReadWrite.All (Application) | Remove-MgServicePrincipalRemoteDesktopSecurityConfiguration, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |

96 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [accessReviewReviewerScope](https://learn.microsoft.com/graph/api/resources/accessreviewreviewerscope?view=graph-rest-1.0)
- [addIn](https://learn.microsoft.com/graph/api/resources/addin?view=graph-rest-1.0)
- [adminConsentRequestPolicy](https://learn.microsoft.com/graph/api/resources/adminconsentrequestpolicy?view=graph-rest-1.0)
- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [applicationServicePrincipal](https://learn.microsoft.com/graph/api/resources/applicationserviceprincipal?view=graph-rest-1.0)
- [applicationTemplate](https://learn.microsoft.com/graph/api/resources/applicationtemplate?view=graph-rest-1.0)
- [appRole](https://learn.microsoft.com/graph/api/resources/approle?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [approvedClientApp](https://learn.microsoft.com/graph/api/resources/approvedclientapp?view=graph-rest-1.0)
- [assignedLabel](https://learn.microsoft.com/graph/api/resources/assignedlabel?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelModerationSettings](https://learn.microsoft.com/graph/api/resources/channelmoderationsettings?view=graph-rest-1.0)
- [clonableteamparts](https://learn.microsoft.com/graph/api/resources/clonableteamparts?view=graph-rest-1.0)
- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [assignmentError](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignmenterror?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [connector](https://learn.microsoft.com/graph/api/resources/connector?view=graph-rest-1.0)
- [connectorGroup](https://learn.microsoft.com/graph/api/resources/connectorgroup?view=graph-rest-1.0)
- [Contract](https://learn.microsoft.com/graph/api/resources/contract?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [credential](https://learn.microsoft.com/graph/api/resources/credential?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [deviceTemplate](https://learn.microsoft.com/graph/api/resources/devicetemplate?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [directoryRoleTemplate](https://learn.microsoft.com/graph/api/resources/directoryroletemplate?view=graph-rest-1.0)
- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [directorySettingTemplate](https://learn.microsoft.com/graph/api/resources/directorysettingtemplate?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [extensionproperty](https://learn.microsoft.com/graph/api/resources/extensionproperty?view=graph-rest-1.0)
- [extensionSchemaProperty](https://learn.microsoft.com/graph/api/resources/extensionschemaproperty?view=graph-rest-1.0)
- [featureRolloutPolicy](https://learn.microsoft.com/graph/api/resources/featurerolloutpolicy?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [federatedIdentityExpression](https://learn.microsoft.com/graph/api/resources/federatedidentityexpression?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupLifecyclePolicy](https://learn.microsoft.com/graph/api/resources/grouplifecyclepolicy?view=graph-rest-1.0)
- [groupSetting](https://learn.microsoft.com/graph/api/resources/groupsetting?view=graph-rest-1.0)
- [groupSettingTemplate](https://learn.microsoft.com/graph/api/resources/groupsettingtemplate?view=graph-rest-1.0)
- [groupWritebackConfiguration](https://learn.microsoft.com/graph/api/resources/groupwritebackconfiguration?view=graph-rest-1.0)
- [hybridAgentUpdaterConfiguration](https://learn.microsoft.com/graph/api/resources/hybridagentupdaterconfiguration?view=graph-rest-1.0)
- [inheritablePermission](https://learn.microsoft.com/graph/api/resources/inheritablepermission?view=graph-rest-1.0)
- [inheritableScopes](https://learn.microsoft.com/graph/api/resources/inheritablescopes?view=graph-rest-1.0)
- [invitation](https://learn.microsoft.com/graph/api/resources/invitation?view=graph-rest-1.0)
- [invitedUserMessageInfo](https://learn.microsoft.com/graph/api/resources/invitedusermessageinfo?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [licenseDetails](https://learn.microsoft.com/graph/api/resources/licensedetails?view=graph-rest-1.0)
- [oAuth2PermissionGrant](https://learn.microsoft.com/graph/api/resources/oauth2permissiongrant?view=graph-rest-1.0)
- [onPremisesAgent](https://learn.microsoft.com/graph/api/resources/onpremisesagent?view=graph-rest-1.0)
- [onPremisesAgentGroup](https://learn.microsoft.com/graph/api/resources/onpremisesagentgroup?view=graph-rest-1.0)
- [onPremisesExtensionAttributes](https://learn.microsoft.com/graph/api/resources/onpremisesextensionattributes?view=graph-rest-1.0)
- [onPremisesPublishingProfile](https://learn.microsoft.com/graph/api/resources/onpremisespublishingprofile?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [passwordSingleSignOnCredentialSet](https://learn.microsoft.com/graph/api/resources/passwordsinglesignoncredentialset?view=graph-rest-1.0)
- [remoteDesktopSecurityConfiguration](https://learn.microsoft.com/graph/api/resources/remotedesktopsecurityconfiguration?view=graph-rest-1.0)
- [samlSingleSignOnSettings](https://learn.microsoft.com/graph/api/resources/samlsinglesignonsettings?view=graph-rest-1.0)
- [schemaextension](https://learn.microsoft.com/graph/api/resources/schemaextension?view=graph-rest-1.0)
- [scopedRoleMembership](https://learn.microsoft.com/graph/api/resources/scopedrolemembership?view=graph-rest-1.0)
- [selfSignedCertificate](https://learn.microsoft.com/graph/api/resources/selfsignedcertificate?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [settingValue](https://learn.microsoft.com/graph/api/resources/settingvalue?view=graph-rest-1.0)
- [subscribedSku](https://learn.microsoft.com/graph/api/resources/subscribedsku?view=graph-rest-1.0)
- [directoryDefinition](https://learn.microsoft.com/graph/api/resources/synchronization-directorydefinition?view=graph-rest-1.0)
- [targetDeviceGroup](https://learn.microsoft.com/graph/api/resources/targetdevicegroup?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [teamsLicensingDetails](https://learn.microsoft.com/graph/api/resources/teamslicensingdetails?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
- [teamvisibilitytype](https://learn.microsoft.com/graph/api/resources/teamvisibilitytype?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRolePermission](https://learn.microsoft.com/graph/api/resources/unifiedrolepermission?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
