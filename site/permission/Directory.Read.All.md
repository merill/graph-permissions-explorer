# Directory.Read.All

> Allows the app to read data in your organization's directory, such as users, groups and apps.

Source: https://graphpermissions.merill.net/permission/Directory.Read.All.html
Last changed: 2026-12-11 (8 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read directory data
- Description: Allows the app to read data in your organization's directory, such as users, groups and apps, without a signed-in user.
- ID: 7ab1d382-f21e-4acd-a863-ba3e13f7da61
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read directory data
- Description: Allows the app to read data in your organization's directory, such as users, groups and apps.
- ID: 06da0dbc-49e2-44d2-8312-53f166ab848a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

> [!CAUTION]
> Directory permissions grant broad access to directory (Microsoft Entra ID) resources such as [user](https://docs.microsoft.com/graph/api/resources/user), [group](https://docs.microsoft.com/graph/api/resources/group), and [device](https://docs.microsoft.com/graph/api/resources/device) in an organization. Whenever possible, choose permissions specific to these resources and avoid using directory permissions.
> 
> Directory permissions might be deprecated in the future.

Before December 3rd, 2020, when the application permission *Directory.Read.All* was granted, the [Directory Readers](https://docs.microsoft.com/entra/identity/role-based-access-control/permissions-reference#directory-writers) directory role was also assigned to the app's service principal. This directory role isn't removed automatically when the associated application permissions are revoked. To remove an application's access to read or write to the directory, customers must also remove any directory roles that were granted to the application.

A service update disabling this behavior began rolling out on December 3rd, 2020. Deployment to all customers completed on January 11th, 2021. Directory roles are no longer automatically assigned when application permissions are granted.

## APIs (377)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/owner` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/source` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/waitingMembers` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/waitingMembers/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotmentSources` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}/allotments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}/defaultAllotment` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotmentSources/{id}/owner` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignmentErrors` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignmentErrors/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignmentErrors/{id}/assignedTo` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignmentErrors/{id}/usageRight` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/assignedTo` | beta | Application, Delegated |  |  |  |
| GET | `/administrativeUnits` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgBetaAdministrativeUnit |
| GET | `/administrativeUnits/{id}` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgBetaAdministrativeUnit |
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| GET | `/administrativeUnits/{id}/members` | beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgBetaAdministrativeUnitMember |
| GET | `/administrativeUnits/{id}/members/{id}` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) |  |
| GET | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgBetaAdministrativeUnitMemberByRef |
| POST | `/administrativeUnits/{id}/members/$ref` | beta | Application |  |  | New-MgBetaAdministrativeUnitMemberByRef |
| GET | `/administrativeUnits/{id}/scopedRoleMembers` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/administrativeUnits/{id}/scopedRoleMembers/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/administrativeUnits/delta` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgBetaAdministrativeUnitDelta |
| GET | `/appCatalogs/teamsApps` | v1.0, beta | Delegated |  | AppCatalog.Submit (Delegated) | Get-MgAppCatalogTeamApp, Get-MgBetaAppCatalogTeamApp |
| GET | `/applications` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplication, Get-MgBetaApplication |
| GET | `/applications(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplicationByAppId, Get-MgApplicationByUniqueName, Get-MgBetaApplicationByAppId, Get-MgBetaApplicationByUniqueName |
| GET | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/applications(appId='{id}')/extensionProperties/{id}` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Read.All (Delegated) |  |
| GET | `/applications(appId='{id}')/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/applications(appId='{id}')/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/applications(appid={id})/owners` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/applications/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplication, Get-MgBetaApplication |
| GET | `/applications/{id}/extensionProperties` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/extensionProperties/{id}` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/federatedIdentityCredentials` | beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgBetaApplicationFederatedIdentityCredential |
| GET | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Read.All (Delegated) | Get-MgBetaApplicationFederatedIdentityCredential |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions/{id}` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Read.All (Application) |  |
| GET | `/applications/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgApplicationOwner, Get-MgBetaApplicationOwner |
| POST | `/applications/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| POST | `/applications/{id}/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgApplicationOwnerByRef, New-MgBetaApplicationOwnerByRef |
| GET | `/applications/delta` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgApplicationDelta, Get-MgBetaApplicationDelta |
| GET | `/auditLogs/directoryaudits` | v1.0, beta | Application, Delegated |  | AuditLog.Read.All (Application) | Get-MgAuditLogDirectoryAudit, Get-MgBetaAuditLogDirectoryAudit |
| GET | `/auditLogs/directoryAudits/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAuditLogDirectoryAudit, Get-MgBetaAuditLogDirectoryAudit |
| GET | `/auditLogs/directoryAudits/microsoft.graph.appManagementAudit` | beta | Application, Delegated |  | AuditLog.Read.All (Application) |  |
| GET | `/auditLogs/directoryAudits/microsoft.graph.appManagementAudit/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/auditLogs/provisioning` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAuditLogProvisioning, Get-MgBetaAuditLogProvisioning |
| GET | `/certificateAuthorities/mutualTlsOauthConfigurations` | beta | Application, Delegated |  | MutualTlsOauthConfiguration.Read.All (Delegated) |  |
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
| GET | `/contacts/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | Group.Read.All (Application) | Get-MgContactTransitiveMemberOf, Get-MgBetaContactTransitiveMemberOf |
| GET | `/contacts/{id}/transitiveReports/$count` | beta | Application, Delegated |  |  | Get-MgBetaContactTransitiveReportCount |
| GET | `/contacts/delta` | v1.0, beta | Application, Delegated |  | OrgContact.Read.All (Application) | Get-MgContactDelta, Get-MgBetaContactDelta |
| GET | `/contracts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContract, Get-MgBetaContract |
| GET | `/contracts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContract, Get-MgBetaContract |
| POST | `/dataclassification/classifyfile` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/dataclassification/classifytext` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/dataclassification/jobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/dataclassification/jobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/dataclassification/sensitivetypes` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/dataclassification/sensitivetypes/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devices` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDevice, Get-MgBetaDevice |
| GET | `/devices(deviceId='{id}')` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceByDeviceId, Get-MgBetaDeviceByDeviceId |
| GET | `/devices(deviceId='{id}')/memberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/registeredOwners` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/registeredUsers` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices(deviceId='{id}')/usageRights` | beta | Application, Delegated |  | Device.Read.All (Application) |  |
| GET | `/devices/{id}` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDevice, Get-MgBetaDevice |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights` | v1.0, beta | Application, Delegated |  | Device.Read.All (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  | Device.Read.All (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/memberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceMemberOf, Get-MgBetaDeviceMemberOf |
| GET | `/devices/{id}/registeredOwners` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceRegisteredOwner, Get-MgBetaDeviceRegisteredOwner |
| GET | `/devices/{id}/registeredUsers` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceRegisteredUser, Get-MgBetaDeviceRegisteredUser |
| GET | `/devices/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgDeviceTransitiveMemberOf, Get-MgBetaDeviceTransitiveMemberOf |
| GET | `/devices/{id}/usageRights` | beta | Application, Delegated |  | Device.Read.All (Application) | Get-MgBetaDeviceUsageRights |
| GET | `/directory/administrativeUnits` | v1.0, beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| GET | `/directory/administrativeUnits/{id}` | v1.0, beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| GET | `/directory/administrativeUnits/{id}/members` | v1.0 | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgDirectoryAdministrativeUnitMember |
| GET | `/directory/administrativeUnits/{id}/members/{id}` | v1.0 | Application, Delegated |  | AdministrativeUnit.Read.All (Application) |  |
| GET | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgDirectoryAdministrativeUnitMemberByRef |
| POST | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application |  |  | New-MgDirectoryAdministrativeUnitMemberByRef |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers/{id}` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| GET | `/directory/subscriptions` | v1.0, beta | Application, Delegated |  | Organization.Read.All (Application) | Get-MgDirectorySubscription, Get-MgBetaDirectorySubscription |
| GET | `/directory/subscriptions(commerceSubscriptionId='{id}')` | v1.0, beta | Application, Delegated |  | Organization.Read.All (Application) | Get-MgDirectorySubscriptionByCommerceSubscriptionId, Get-MgBetaDirectorySubscriptionByCommerceSubscriptionId, Get-MgBetaDirectorySubscriptionByOcpSubscriptionId |
| GET | `/directory/subscriptions/{id}` | v1.0, beta | Application, Delegated |  | Organization.Read.All (Application) | Get-MgDirectorySubscription, Get-MgBetaDirectorySubscription |
| GET | `/directoryObjects/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObject, Get-MgBetaDirectoryObject |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/getAvailableExtensionProperties` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectAvailableExtensionProperty |
| POST | `/directoryObjects/getByIds` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectById, Get-MgBetaDirectoryObjectById |
| POST | `/directoryObjects/validateProperties` | v1.0, beta | Application, Delegated |  | Group.Read.All (Application) | Test-MgDirectoryObjectProperty, Test-MgBetaDirectoryObjectProperty |
| GET | `/directoryRoles` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| GET | `/directoryRoles(roleTemplateId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleByRoleTemplateId, Get-MgBetaDirectoryRoleByRoleTemplateId |
| GET | `/directoryRoles(roleTemplateId='{id}')/members` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoles(roleTemplateId='{id}')/scopedMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoles/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| GET | `/directoryRoles/{id}/members` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleMember, Get-MgBetaDirectoryRoleMember |
| GET | `/directoryroles/{id}/scopedMembers` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleScopedMember, Get-MgBetaDirectoryRoleScopedMember |
| GET | `/directoryRoles/delta` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleDelta, Get-MgBetaDirectoryRoleDelta |
| GET | `/directoryRoleTemplates` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| GET | `/directoryRoleTemplates/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| GET | `/directorySettingTemplates` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySettingTemplate |
| GET | `/directorySettingTemplates/{id}` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySettingTemplate |
| GET | `/domains` | v1.0, beta | Application, Delegated |  | Domain.Read.All (Application) | Get-MgDomain, Get-MgBetaDomain |
| GET | `/domains/{id}` | v1.0, beta | Application, Delegated |  | Domain.Read.All (Application) | Get-MgDomain, Get-MgBetaDomain |
| GET | `/domains/{id}/rootDomain` | v1.0 | Application, Delegated |  | Domain.Read.All (Application) | Get-MgDomainRootDomain |
| GET | `/domains/contoso.com/rootDomain` | beta | Application, Delegated |  | Domain.Read.All (Application) |  |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/education/classes/{id}/group` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEducationClassGroup |
| GET | `/education/me/user` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgEducationMeUser, Get-MgBetaEducationMeUser |
| GET | `/education/schools/{id}/administrativeUnit` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEducationSchoolAdministrativeUnit, Get-MgBetaEducationSchoolAdministrativeUnit |
| GET | `/education/users/{id}/user` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) |  |
| GET | `/groupLifecyclePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupLifecyclePolicy, Get-MgBetaGroupLifecyclePolicy |
| GET | `/groupLifecyclePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupLifecyclePolicy, Get-MgBetaGroupLifecyclePolicy |
| GET | `/groups` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| POST | `/groups` | v1.0 | Application, Delegated |  | Group.Create (Application) | New-MgGroup |
| PATCH | `/groups(uniqueName='uniqueName')` | v1.0, beta | Application, Delegated |  |  | Update-MgGroupByUniqueName, Update-MgBetaGroupByUniqueName |
| GET | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application) | Get-MgGroup, Get-MgBetaGroup |
| GET | `/groups/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupAppRoleAssignment, Get-MgBetaGroupAppRoleAssignment |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| GET | `/groups/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/groups/{id}/groupLifecyclePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupLifecyclePolicyByGroup, Get-MgBetaGroupLifecyclePolicyByGroup |
| GET | `/groups/{id}/memberOf` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberOf, Get-MgBetaGroupMemberOf |
| GET | `/groups/{id}/members` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupMember, Get-MgBetaGroupMember |
| GET | `/groups/{id}/owners` | v1.0, beta | Application, Delegated |  | GroupMember.Read.All (Application) | Get-MgGroupOwner, Get-MgBetaGroupOwner |
| GET | `/groups/{id}/settings` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groups/{id}/sponsorOf` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/$count` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentity` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentityBlueprint` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentIdentityBlueprintPrincipal` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.agentUser` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.application` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.servicePrincipal` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/sponsorOf/microsoft.graph.user` | beta | Application, Delegated |  | Group.Read.All (Application) |  |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/groups/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupTransitiveMemberOf, Get-MgBetaGroupTransitiveMemberOf |
| GET | `/groups/{id}/transitiveMembers` | v1.0, beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgGroupTransitiveMember, Get-MgBetaGroupTransitiveMember |
| GET | `/groups/delta` | v1.0, beta | Application, Delegated |  | Group.ReadBasic.All (Application) | Get-MgGroupDelta, Get-MgBetaGroupDelta |
| GET | `/groups/dynamicMembershipProcessingStatus(state={id},dynamicMembershipPriority={id})` | beta | Application, Delegated |  | GroupMember.Read.All (Application) |  |
| GET | `/groupSettings` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| GET | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) |  |
| GET | `/groupSettingTemplates` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSettingTemplateGroupSettingTemplate |
| GET | `/groupSettingTemplates/{id}` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSettingTemplateGroupSettingTemplate |
| GET | `/me` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/me/appRoleAssignedResources` | beta | Delegated | Delegated |  | Get-MgBetaUserAppRoleAssignedResource |
| GET | `/me/appRoleAssignments` | v1.0, beta | Application, Delegated | Application | AppRoleAssignment.ReadWrite.All (Delegated) | Get-MgUserAppRoleAssignment, Get-MgBetaUserAppRoleAssignment |
| POST | `/me/checkmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/me/cloudLicensing/assignmentErrors` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignmentErrors/{id}` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignments` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/createdObjects` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/me/directReports` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| POST | `/me/getmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/me/inheritedoauth2permissiongrants` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/joinedTeams` | v1.0, beta | Delegated |  | Team.ReadBasic.All (Delegated) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/me/licenseDetails` | v1.0, beta | Delegated |  | LicenseAssignment.Read.All (Delegated) | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/me/manager` | v1.0, beta | Delegated |  | User.Read.All (Delegated) | Get-MgUserManager, Get-MgBetaUserManager |
| GET | `/me/memberOf` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/oauth2PermissionGrants` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOauth2PermissionGrant, Get-MgBetaUserOauth2PermissionGrant |
| GET | `/me/ownedDevices` | v1.0 | Delegated |  | User.Read (Delegated) | Get-MgUserOwnedDevice |
| GET | `/me/ownedObjects` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/me/registeredDevices` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserRegisteredDevice, Get-MgBetaUserRegisteredDevice |
| GET | `/me/scopedRoleMemberOf` | beta | Delegated | Delegated |  | Get-MgBetaUserScopedRoleMemberOf |
| GET | `/me/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| GET | `/oauth2PermissionGrants` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOauth2PermissionGrant, Get-MgBetaOauth2PermissionGrant |
| GET | `/oauth2PermissionGrants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOauth2PermissionGrant, Get-MgBetaOauth2PermissionGrant |
| GET | `/oauth2PermissionGrants/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOauth2PermissionGrantDelta, Get-MgBetaOauth2PermissionGrantDelta |
| GET | `/organization` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| GET | `/policies/adminConsentRequestPolicy` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyAdminConsentRequestPolicy, Get-MgBetaPolicyAdminConsentRequestPolicy |
| GET | `/policies/claimsMappingPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyClaimMappingPolicyApplyTo, Get-MgBetaPolicyClaimMappingPolicyApplyTo |
| GET | `/policies/homeRealmDiscoveryPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyHomeRealmDiscoveryPolicyApplyTo, Get-MgBetaPolicyHomeRealmDiscoveryPolicyApplyTo |
| GET | `/policies/permissionGrantPolicies/{id}/excludes` | v1.0, beta | Application, Delegated |  | Policy.Read.PermissionGrant (Application) | Get-MgPolicyPermissionGrantPolicyExclude, Get-MgBetaPolicyPermissionGrantPolicyExclude |
| GET | `/policies/permissionGrantPolicies/{id}/includes` | v1.0, beta | Application, Delegated |  | Policy.Read.PermissionGrant (Application) | Get-MgPolicyPermissionGrantPolicyInclude, Get-MgBetaPolicyPermissionGrantPolicyInclude |
| GET | `/policies/tokenIssuancePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyTokenIssuancePolicyApplyTo, Get-MgBetaPolicyTokenIssuancePolicyApplyTo |
| GET | `/policies/tokenLifetimePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyTokenLifetimePolicyApplyTo, Get-MgBetaPolicyTokenLifetimePolicyApplyTo |
| GET | `/privilegedroleassignmentrequests` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRoleAssignmentRequest |
| POST | `/privilegedroleassignmentrequests/my` | beta | Delegated | Delegated |  |  |
| GET | `/reports/appCredentialSignInActivities` | beta | Application, Delegated |  | AuditLog.Read.All (Application) | Get-MgBetaReportAppCredentialSignInActivity |
| GET | `/reports/appCredentialSignInActivities/{id}` | beta | Application, Delegated |  | AuditLog.Read.All (Application) | Get-MgBetaReportAppCredentialSignInActivity |
| GET | `/reports/identityAnalytics/groups` | beta | Application, Delegated |  | Reports.Read.All (Application) | Get-MgBetaReportIdentityAnalyticGroup |
| GET | `/reports/identityAnalytics/groups/{id}` | beta | Application, Delegated |  | Reports.Read.All (Application) | Get-MgBetaReportIdentityAnalyticGroup |
| GET | `/reports/servicePrincipalSignInActivities` | beta | Application, Delegated |  | AuditLog.Read.All (Application) | Get-MgBetaReportServicePrincipalSignInActivity |
| GET | `/reports/servicePrincipalSignInActivities/{id}` | beta | Application, Delegated |  | AuditLog.Read.All (Application) | Get-MgBetaReportServicePrincipalSignInActivity |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/rolemanagement/directory/roledefinitions/{id}/assignedprincipals` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) |  |
| GET | `/roleManagement/directory/roleDefinitions/{id}/assignedPrincipals(transitive=@transitive,directoryScopeType='@directoryScopeType',directoryScopeId='@directoryScopeId')` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Invoke-MgBetaAssignedRoleManagementDirectoryRoleDefinitionPrincipal |
| GET | `/roleManagement/directory/transitiveRoleAssignments?$filter=principalIdeq'{id}'` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryTransitiveRoleAssignment |
| GET | `/rolemanagement/exchange/roleassignments` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roleassignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/servicePrincipals` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| GET | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalByAppId, Get-MgBetaServicePrincipalByAppId |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments/{id}` | v1.0, beta | Application |  |  |  |
| GET | `/servicePrincipals(appId='{id}')/createdObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/createPasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/delegatedPermissionClassifications` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/deletePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/getPasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/memberOf` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/oauth2PermissionGrants` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/ownedObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/owners` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/transitiveMemberOf` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/updatePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/serviceprincipals(appid={id})/inheritedoauth2permissiongrants` | beta | Application, Delegated | Delegated |  |  |
| POST | `/serviceprincipals(appid={id})/owners` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| GET | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignedTo, Get-MgBetaServicePrincipalAppRoleAssignedTo |
| POST | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | New-MgServicePrincipalAppRoleAssignedTo, New-MgBetaServicePrincipalAppRoleAssignedTo |
| GET | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | New-MgServicePrincipalAppRoleAssignment, New-MgBetaServicePrincipalAppRoleAssignment |
| GET | `/servicePrincipals/{id}/appRoleAssignments/{id}` | v1.0, beta | Application |  |  | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| GET | `/servicePrincipals/{id}/createdObjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalCreatedObject, Get-MgBetaServicePrincipalCreatedObject |
| POST | `/servicePrincipals/{id}/createPasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| GET | `/servicePrincipals/{id}/delegatedPermissionClassifications` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalDelegatedPermissionClassification, Get-MgBetaServicePrincipalDelegatedPermissionClassification |
| POST | `/servicePrincipals/{id}/deletePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| POST | `/servicePrincipals/{id}/getPasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| GET | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/serviceprincipals/{id}/inheritedoauth2permissiongrants` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/memberOf` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberOf, Get-MgBetaServicePrincipalMemberOf |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/ownedObjects` | v1.0 | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/oauth2PermissionGrants` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalOauth2PermissionGrant, Get-MgBetaServicePrincipalOauth2PermissionGrant |
| GET | `/servicePrincipals/{id}/ownedObjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalOwnedObject, Get-MgBetaServicePrincipalOwnedObject |
| POST | `/serviceprincipals/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) |  |
| GET | `/servicePrincipals/{id}/owners` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalOwner, Get-MgBetaServicePrincipalOwner |
| POST | `/servicePrincipals/{id}/owners/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalOwnerByRef, New-MgBetaServicePrincipalOwnerByRef |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfiguration, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| GET | `/servicePrincipals/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalTransitiveMemberOf, Get-MgBetaServicePrincipalTransitiveMemberOf |
| POST | `/servicePrincipals/{id}/updatePasswordSingleSignOnCredentials` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaServicePrincipalPasswordSingleSignOnCredential |
| GET | `/servicePrincipals/delta` | v1.0, beta | Application, Delegated | Delegated | Application.ReadWrite.OwnedBy (Application) | Get-MgServicePrincipalDelta, Get-MgBetaServicePrincipalDelta |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/inheritedAppRoleAssignments` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/inheritedOauth2PermissionGrants` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/settings` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySetting |
| GET | `/settings/{id}` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySetting |
| GET | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/subscribedSkus` | v1.0, beta | Application, Delegated |  | LicenseAssignment.Read.All (Application) | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| GET | `/subscribedSkus/{id}` | v1.0, beta | Application, Delegated |  | LicenseAssignment.Read.All (Application) | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| GET | `/teams/{id}` | v1.0, beta | Application, Delegated |  | TeamSettings.Read.Group (Application), Team.ReadBasic.All (Delegated) | Get-MgTeam, Get-MgBetaTeam |
| GET | `/teams/{id}/channels` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.Read.Group (Application), TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application, Delegated |  | TeamsAppInstallation.Read.Group (Application), TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/tenantRelationships/multiTenantOrganization/tenants` | v1.0, beta | Application, Delegated |  | MultiTenantOrganization.Read.All (Application), MultiTenantOrganization.ReadBasic.All (Delegated) | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| GET | `/tenantRelationships/multiTenantOrganization/tenants/{id}` | v1.0, beta | Application, Delegated |  | MultiTenantOrganization.ReadWrite.All (Application) | Get-MgTenantRelationshipMultiTenantOrganizationTenant, Get-MgBetaTenantRelationshipMultiTenantOrganizationTenant |
| GET | `/users` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0 | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser |
| GET | `/users/{id}/appRoleAssignedResources` | beta | Delegated | Delegated |  | Get-MgBetaUserAppRoleAssignedResource |
| GET | `/users/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application | AppRoleAssignment.ReadWrite.All (Delegated) | Get-MgUserAppRoleAssignment, Get-MgBetaUserAppRoleAssignment |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/users/{id}/cloudLicensing/assignmentErrors` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignmentErrors/{id}` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/createdObjects` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/users/{id}/directReports` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/users/{id}/joinedTeams` | v1.0, beta | Delegated |  | Team.ReadBasic.All (Delegated) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/users/{id}/licenseDetails` | v1.0, beta | Delegated |  | LicenseAssignment.Read.All (Delegated) | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/users/{id}/licenseDetails/getTeamsLicensingDetails` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserLicenseDetailTeamLicensingDetail, Get-MgBetaUserLicenseDetailTeamLicensingDetail |
| GET | `/users/{id}/manager` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) | Get-MgUserManager, Get-MgBetaUserManager |
| GET | `/users/{id}/memberOf` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/oauth2PermissionGrants` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOauth2PermissionGrant, Get-MgBetaUserOauth2PermissionGrant |
| GET | `/users/{id}/ownedDevices` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserOwnedDevice, Get-MgBetaUserOwnedDevice |
| GET | `/users/{id}/ownedObjects` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/users/{id}/registeredDevices` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserRegisteredDevice, Get-MgBetaUserRegisteredDevice |
| GET | `/users/{id}/scopedRoleMemberOf` | beta | Delegated | Delegated |  | Get-MgBetaUserScopedRoleMemberOf |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |
| GET | `/users/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| GET | `/users/{id}/transitiveReports/$count` | beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgBetaUserTransitiveReportCount |
| GET | `/users/{id}/usageRights` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/users/delta` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) | Get-MgUserDelta, Get-MgBetaUserDelta |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |

## Data it exposes

- [adminConsentRequestPolicy](https://learn.microsoft.com/graph/api/resources/adminconsentrequestpolicy?view=graph-rest-1.0)
- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [appCredentialSignInActivity](https://learn.microsoft.com/graph/api/resources/appcredentialsigninactivity?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appManagementAudit](https://learn.microsoft.com/graph/api/resources/appmanagementaudit?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [approvedClientApp](https://learn.microsoft.com/graph/api/resources/approvedclientapp?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [claimsMappingPolicy](https://learn.microsoft.com/graph/api/resources/claimsmappingpolicy?view=graph-rest-1.0)
- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [assignmentError](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignmenterror?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [companySubscription](https://learn.microsoft.com/graph/api/resources/companysubscription?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [Contract](https://learn.microsoft.com/graph/api/resources/contract?view=graph-rest-1.0)
- [credential](https://learn.microsoft.com/graph/api/resources/credential?view=graph-rest-1.0)
- [delegatedPermissionClassification](https://learn.microsoft.com/graph/api/resources/delegatedpermissionclassification?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryAudit](https://learn.microsoft.com/graph/api/resources/directoryaudit?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryObjectPartnerReference](https://learn.microsoft.com/graph/api/resources/directoryobjectpartnerreference?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [directoryRoleTemplate](https://learn.microsoft.com/graph/api/resources/directoryroletemplate?view=graph-rest-1.0)
- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [directorySettingTemplate](https://learn.microsoft.com/graph/api/resources/directorysettingtemplate?view=graph-rest-1.0)
- [domain](https://learn.microsoft.com/graph/api/resources/domain?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extensionproperty](https://learn.microsoft.com/graph/api/resources/extensionproperty?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupAnalytics](https://learn.microsoft.com/graph/api/resources/groupanalytics?view=graph-rest-1.0)
- [groupLifecyclePolicy](https://learn.microsoft.com/graph/api/resources/grouplifecyclepolicy?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [groupSetting](https://learn.microsoft.com/graph/api/resources/groupsetting?view=graph-rest-1.0)
- [groupSettingTemplate](https://learn.microsoft.com/graph/api/resources/groupsettingtemplate?view=graph-rest-1.0)
- [homeRealmDiscoveryPolicy](https://learn.microsoft.com/graph/api/resources/homerealmdiscoverypolicy?view=graph-rest-1.0)
- [identityAnalyticsRoot](https://learn.microsoft.com/graph/api/resources/identityanalyticsroot?view=graph-rest-1.0)
- [inheritablePermission](https://learn.microsoft.com/graph/api/resources/inheritablepermission?view=graph-rest-1.0)
- [licenseDetails](https://learn.microsoft.com/graph/api/resources/licensedetails?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiTenantOrganizationMember](https://learn.microsoft.com/graph/api/resources/multitenantorganizationmember?view=graph-rest-1.0)
- [mutualTlsOauthConfiguration](https://learn.microsoft.com/graph/api/resources/mutualtlsoauthconfiguration?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [oAuth2PermissionGrant](https://learn.microsoft.com/graph/api/resources/oauth2permissiongrant?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [passwordSingleSignOnCredentialSet](https://learn.microsoft.com/graph/api/resources/passwordsinglesignoncredentialset?view=graph-rest-1.0)
- [permissionGrantConditionSet](https://learn.microsoft.com/graph/api/resources/permissiongrantconditionset?view=graph-rest-1.0)
- [permissionGrantPolicy](https://learn.microsoft.com/graph/api/resources/permissiongrantpolicy?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [provisioningObjectSummary](https://learn.microsoft.com/graph/api/resources/provisioningobjectsummary?view=graph-rest-1.0)
- [remoteDesktopSecurityConfiguration](https://learn.microsoft.com/graph/api/resources/remotedesktopsecurityconfiguration?view=graph-rest-1.0)
- [scopedRoleMembership](https://learn.microsoft.com/graph/api/resources/scopedrolemembership?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [servicePrincipalSignInActivity](https://learn.microsoft.com/graph/api/resources/serviceprincipalsigninactivity?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscribedSku](https://learn.microsoft.com/graph/api/resources/subscribedsku?view=graph-rest-1.0)
- [targetDeviceGroup](https://learn.microsoft.com/graph/api/resources/targetdevicegroup?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsLicensingDetails](https://learn.microsoft.com/graph/api/resources/teamslicensingdetails?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [tokenIssuancePolicy](https://learn.microsoft.com/graph/api/resources/tokenissuancepolicy?view=graph-rest-1.0)
- [tokenLifetimePolicy](https://learn.microsoft.com/graph/api/resources/tokenlifetimepolicy?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
