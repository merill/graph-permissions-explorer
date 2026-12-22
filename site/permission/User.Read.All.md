# User.Read.All

> Allows the app to read the full set of profile properties, reports, and managers of other users in your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User.Read.All.html
Last changed: 2026-12-05 (18 APIs added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read all users' full profiles
- Description: Allows the app to read user profiles without a signed in user.
- ID: df021288-bdef-4463-88db-98f22de89214
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' full profiles
- Description: Allows the app to read the full set of profile properties, reports, and managers of other users in your organization, on behalf of the signed-in user.
- ID: a154be20-db9c-4678-8ab7-66f6cc099a59
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (302)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/cloudLicensing/allotments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/allotments/{id}/waitingMembers` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/allotment` | beta | Application, Delegated |  |  |  |
| GET | `/admin/cloudLicensing/assignments/{id}/assignedTo` | beta | Application, Delegated |  |  |  |
| GET | `/admin/people/itemInsights` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgAdminPeopleItemInsight, Get-MgBetaAdminPeopleItemInsight |
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  |  | Get-MgBetaAdministrativeUnitExtension |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| GET | `/dataPolicyOperations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDataPolicyOperation, Get-MgBetaDataPolicyOperation |
| GET | `/deviceAppManagement/managedEBookCategories` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookCategory |
| GET | `/deviceAppManagement/managedEBookCategories/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookCategory |
| GET | `/deviceAppManagement/managedEBooks` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBook |
| GET | `/deviceAppManagement/managedEBooks/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBook |
| GET | `/deviceAppManagement/managedEBooks/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookAssignment |
| GET | `/deviceAppManagement/managedEBooks/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookAssignment |
| GET | `/deviceAppManagement/managedEBooks/{id}/categories` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/managedEBooks/{id}/categories/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/managedEBooks/{id}/deviceStates` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookDeviceState |
| GET | `/deviceAppManagement/managedEBooks/{id}/installSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookInstallSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| GET | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItem, Get-MgBetaDirectoryDeletedItem |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsAdministrativeUnit, Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsApplication, Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsGroup, Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsServicePrincipal, Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsUser, Get-MgBetaDirectoryDeletedItemAsUser |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.administrativeUnit')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.application')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.appRoleAssignment')orisof('microsoft.graph.user')` | v1.0 | Delegated | Delegated |  | Get-MgDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.device')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.directoryRole')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.group')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.orgContact')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.servicePrincipal')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.user')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application |  |  |  |
| POST | `/groups` | v1.0 | Application, Delegated |  | Group.Create (Application) | New-MgGroup |
| PATCH | `/groups(uniqueName='uniqueName')` | v1.0, beta | Application, Delegated |  |  | Update-MgGroupByUniqueName, Update-MgBetaGroupByUniqueName |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| GET | `/groups/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/groups/{id}/evaluateDynamicMembership` | beta | Delegated | Delegated |  | Test-MgBetaGroupDynamicMembership |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| POST | `/groups/evaluateDynamicMembership` | beta | Delegated | Delegated |  | Test-MgBetaGroupDynamicMembershipRule |
| GET | `/me` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| PATCH | `/me` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application), User.ReadWrite (Delegated) | Update-MgUser, Update-MgBetaUser |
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
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/me/createdObjects` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/me/directReports` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| GET | `/me/findRoomLists` | beta | Delegated |  | User.Read (Delegated) | Find-MgBetaUserRoomList |
| GET | `/me/findRooms` | beta | Delegated |  | User.Read (Delegated) | Find-MgBetaUserRoom |
| GET | `/me/findrooms(roomlist={id})` | beta | Delegated |  | User.ReadBasic.All (Delegated) |  |
| POST | `/me/getmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/me/invitedBy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserInvitedBy |
| GET | `/me/joinedTeams` | v1.0, beta | Delegated |  | Team.ReadBasic.All (Delegated) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/me/licenseDetails` | v1.0, beta | Delegated |  | LicenseAssignment.Read.All (Delegated) | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/me/manager` | v1.0, beta | Delegated | Delegated |  | Get-MgUserManager, Get-MgBetaUserManager |
| GET | `/me/memberOf` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/memberof/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/outlook/supportedLanguages` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgSupportedUserOutlookLanguage, Invoke-MgBetaSupportedUserOutlookLanguage |
| GET | `/me/outlook/supportedTimeZones` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgTimeUserOutlook, Invoke-MgBetaTimeUserOutlook |
| GET | `/me/outlook/supportedTimeZones(TimeZoneStandard=microsoft.graph.timeZoneStandard'{id}')` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/ownedDevices` | v1.0 | Delegated |  | User.Read (Delegated) | Get-MgUserOwnedDevice |
| GET | `/me/ownedObjects` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/me/profile` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfile |
| GET | `/me/profile/account` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| GET | `/me/profile/account/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| GET | `/me/profile/addresses` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| GET | `/me/profile/addresses/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| GET | `/me/profile/anniversaries` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| GET | `/me/profile/anniversaries/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| GET | `/me/profile/awards` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| GET | `/me/profile/awards/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| GET | `/me/profile/certifications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| GET | `/me/profile/certifications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| GET | `/me/profile/educationalActivities` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/educationalActivities/{id}` | beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/emails` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| GET | `/me/profile/emails/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| GET | `/me/profile/interests` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| GET | `/me/profile/interests/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| GET | `/me/profile/languages` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| GET | `/me/profile/languages/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| GET | `/me/profile/names` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| POST | `/me/profile/names` | beta | Delegated |  | User.Read (Delegated) | New-MgBetaUserProfileName |
| GET | `/me/profile/names/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| GET | `/me/profile/notes` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| GET | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| PATCH | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Update-MgBetaUserProfileNote |
| DELETE | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Remove-MgBetaUserProfileNote |
| GET | `/me/profile/patents` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| GET | `/me/profile/patents/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| GET | `/me/profile/phones` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| GET | `/me/profile/phones/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| GET | `/me/profile/positions` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| GET | `/me/profile/positions/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| GET | `/me/profile/projects` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| GET | `/me/profile/projects/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| GET | `/me/profile/publications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| GET | `/me/profile/publications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| GET | `/me/profile/skills` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| GET | `/me/profile/skills/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| GET | `/me/profile/webAccounts` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| GET | `/me/profile/webAccounts/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| GET | `/me/profile/websites` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| GET | `/me/profile/websites/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| GET | `/me/registeredDevices` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserRegisteredDevice, Get-MgBetaUserRegisteredDevice |
| GET | `/me/responsibilities` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/settings/` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserSetting, Get-MgBetaUserSetting |
| GET | `/me/settings/regionalAndLanguageSettings` | beta | Application, Delegated |  | User.Read (Delegated) | Get-MgBetaUserSettingRegionalAndLanguageSetting |
| GET | `/me/sponsorOf` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserSponsorOf, Get-MgBetaUserSponsorOf |
| GET | `/me/sponsors` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserSponsor, Get-MgBetaUserSponsor |
| GET | `/me/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| POST | `/me/translateExchangeIds` | v1.0, beta | Application, Delegated | Application | User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/organization` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}/branding` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgOrganizationBranding, Get-MgBetaOrganizationBranding |
| GET | `/organization/{id}/branding/localizations` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| GET | `/organization/{id}/settings` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaOrganizationSetting |
| GET | `/organization/{id}/settings/itemInsights` | beta | Delegated | Delegated |  | Get-MgBetaOrganizationSettingItemInsight |
| GET | `/organization/{id}/settings/peopleInsights` | beta | Delegated | Delegated |  | Get-MgBetaOrganizationSettingPersonInsight |
| GET | `/organization/{id}/settings/profilecardproperties` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/organization/{id}/settings/profilecardproperties/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| GET | `/settings/regionalandlanguagesettings` | beta | Application, Delegated | Application | User.Read (Delegated) |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/users` | v1.0, beta | Application, Delegated | Application | User.ReadBasic.All (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0 | Application, Delegated | Application | User.Read (Delegated) | Get-MgUser |
| GET | `/users/{id}/accessibleTenants` | beta | Application, Delegated | Application, Delegated |  |  |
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
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/users/{id}/createdObjects` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/users/{id}/deleteddatetime` | v1.0, beta | Application | Application |  |  |
| GET | `/users/{id}/directReports` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| GET | `/users/{id}/findRoomLists` | beta | Delegated |  | User.Read (Delegated) | Find-MgBetaUserRoomList |
| GET | `/users/{id}/findRooms` | beta | Delegated |  | User.Read (Delegated) | Find-MgBetaUserRoom |
| GET | `/users/{id}/findrooms(roomlist={id})` | beta | Application, Delegated | Application | User.ReadBasic.All (Delegated) |  |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/users/{id}/invitedBy` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserInvitedBy |
| GET | `/users/{id}/joinedTeams` | v1.0, beta | Delegated |  | Team.ReadBasic.All (Delegated) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/users/{id}/licenseDetails` | v1.0, beta | Delegated |  | LicenseAssignment.Read.All (Delegated) | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/users/{id}/manager` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserManager, Get-MgBetaUserManager |
| GET | `/users/{id}/memberof/{id}` | v1.0, beta | Application | Application |  | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/microsoft.graph.agentUser?$select=id,managerApplications` | v1.0 | Application, Delegated |  | User.ReadBasic.All (Application) |  |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  |  |  |
| GET | `/users/{id}/organizationalUnitParent` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/outlook/supportedLanguages` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgSupportedUserOutlookLanguage, Invoke-MgBetaSupportedUserOutlookLanguage |
| GET | `/users/{id}/outlook/supportedTimeZones` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgTimeUserOutlook, Invoke-MgBetaTimeUserOutlook |
| GET | `/users/{id}/outlook/supportedTimeZones(TimeZoneStandard=microsoft.graph.timeZoneStandard'{id}')` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/ownedDevices` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserOwnedDevice, Get-MgBetaUserOwnedDevice |
| GET | `/users/{id}/ownedObjects` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/users/{id}/photo` | v1.0, beta | Application |  | ProfilePhoto.Read.All (Application) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/users/{id}/photos` | v1.0, beta | Application |  | ProfilePhoto.Read.All (Application) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photos/{id}` | v1.0, beta | Application |  | ProfilePhoto.Read.All (Application) |  |
| GET | `/users/{id}/profile` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfile |
| GET | `/users/{id}/profile/account` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/account/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/addresses` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/addresses/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/anniversaries` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/awards` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/awards/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/certifications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/certifications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/educationalActivities` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/educationalactivities/{id}` | beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/emails` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/emails/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/interests` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/interests/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/languages` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/languages/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/names` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| POST | `/users/{id}/profile/names` | beta | Delegated |  | User.Read (Delegated) | New-MgBetaUserProfileName |
| GET | `/users/{id}/profile/names/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| GET | `/users/{id}/profile/notes` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| PATCH | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Update-MgBetaUserProfileNote |
| DELETE | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Remove-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/patents` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/patents/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/phones` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/phones/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/positions` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/positions/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/projects` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/projects/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/publications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/publications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/skills` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/skills/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/webAccounts` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/websites` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| GET | `/users/{id}/profile/websites/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| GET | `/users/{id}/registeredDevices` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserRegisteredDevice, Get-MgBetaUserRegisteredDevice |
| GET | `/users/{id}/responsibilities` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserSetting, Get-MgBetaUserSetting |
| GET | `/users/{id}/settings/exchange` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserSettingExchange, Get-MgBetaUserSettingExchange |
| GET | `/users/{id}/settings/regionalAndLanguageSettings` | beta | Application, Delegated |  | User.Read (Delegated) | Get-MgBetaUserSettingRegionalAndLanguageSetting |
| GET | `/users/{id}/settings/shiftPreferences` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingShiftPreference, Get-MgBetaUserSettingShiftPreference |
| GET | `/users/{id}/sponsorOf` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserSponsorOf, Get-MgBetaUserSponsorOf |
| GET | `/users/{id}/sponsors` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserSponsor, Get-MgBetaUserSponsor |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |
| GET | `/users/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| GET | `/users/{id}/transitiveReports/$count` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserTransitiveReportCount |
| POST | `/users/{id}/translateexchangeids` | v1.0, beta | Application, Delegated | Application | User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/users/{id}/usageRights` | beta | Application, Delegated | Application | User.Read (Delegated) |  |
| GET | `/users/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserDelta, Get-MgBetaUserDelta |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |
| GET | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |
| PATCH | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application) |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [assignmentError](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignmenterror?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [convertIdResult](https://learn.microsoft.com/graph/api/resources/convertidresult?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [dataPolicyOperation](https://learn.microsoft.com/graph/api/resources/datapolicyoperation?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [educationalActivity](https://learn.microsoft.com/graph/api/resources/educationalactivity?view=graph-rest-1.0)
- [emailAddress](https://learn.microsoft.com/graph/api/resources/emailaddress?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [evaluateDynamicMembershipResult](https://learn.microsoft.com/graph/api/resources/evaluatedynamicmembershipresult?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [exchangeSettings](https://learn.microsoft.com/graph/api/resources/exchangesettings?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [inferenceData](https://learn.microsoft.com/graph/api/resources/inferencedata?view=graph-rest-1.0)
- [insightsSettings](https://learn.microsoft.com/graph/api/resources/insightssettings?view=graph-rest-1.0)
- [deviceInstallState](https://learn.microsoft.com/graph/api/resources/intune-books-deviceinstallstate?view=graph-rest-1.0)
- [eBookInstallSummary](https://learn.microsoft.com/graph/api/resources/intune-books-ebookinstallsummary?view=graph-rest-1.0)
- [iosVppEBook](https://learn.microsoft.com/graph/api/resources/intune-books-iosvppebook?view=graph-rest-1.0)
- [iosVppEBookAssignment](https://learn.microsoft.com/graph/api/resources/intune-books-iosvppebookassignment?view=graph-rest-1.0)
- [managedEBook](https://learn.microsoft.com/graph/api/resources/intune-books-managedebook?view=graph-rest-1.0)
- [managedEBookAssignment](https://learn.microsoft.com/graph/api/resources/intune-books-managedebookassignment?view=graph-rest-1.0)
- [managedEBookCategory](https://learn.microsoft.com/graph/api/resources/intune-books-managedebookcategory?view=graph-rest-1.0)
- [userInstallStateSummary](https://learn.microsoft.com/graph/api/resources/intune-books-userinstallstatesummary?view=graph-rest-1.0)
- [itemAddress](https://learn.microsoft.com/graph/api/resources/itemaddress?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [itemEmail](https://learn.microsoft.com/graph/api/resources/itememail?view=graph-rest-1.0)
- [itemFacet](https://learn.microsoft.com/graph/api/resources/itemfacet?view=graph-rest-1.0)
- [itemPatent](https://learn.microsoft.com/graph/api/resources/itempatent?view=graph-rest-1.0)
- [itemPhone](https://learn.microsoft.com/graph/api/resources/itemphone?view=graph-rest-1.0)
- [itemPublication](https://learn.microsoft.com/graph/api/resources/itempublication?view=graph-rest-1.0)
- [languageProficiency](https://learn.microsoft.com/graph/api/resources/languageproficiency?view=graph-rest-1.0)
- [licenseDetails](https://learn.microsoft.com/graph/api/resources/licensedetails?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [localeInfo](https://learn.microsoft.com/graph/api/resources/localeinfo?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [objectIdentity](https://learn.microsoft.com/graph/api/resources/objectidentity?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [onPremisesExtensionAttributes](https://learn.microsoft.com/graph/api/resources/onpremisesextensionattributes?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [organizationalBranding](https://learn.microsoft.com/graph/api/resources/organizationalbranding?view=graph-rest-1.0)
- [organizationalBrandingLocalization](https://learn.microsoft.com/graph/api/resources/organizationalbrandinglocalization?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [personAnniversary](https://learn.microsoft.com/graph/api/resources/personanniversary?view=graph-rest-1.0)
- [personAnnotation](https://learn.microsoft.com/graph/api/resources/personannotation?view=graph-rest-1.0)
- [personAward](https://learn.microsoft.com/graph/api/resources/personaward?view=graph-rest-1.0)
- [personCertification](https://learn.microsoft.com/graph/api/resources/personcertification?view=graph-rest-1.0)
- [personInterest](https://learn.microsoft.com/graph/api/resources/personinterest?view=graph-rest-1.0)
- [personName](https://learn.microsoft.com/graph/api/resources/personname?view=graph-rest-1.0)
- [personResponsibility](https://learn.microsoft.com/graph/api/resources/personresponsibility?view=graph-rest-1.0)
- [personWebsite](https://learn.microsoft.com/graph/api/resources/personwebsite?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [profile](https://learn.microsoft.com/graph/api/resources/profile?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [projectParticipation](https://learn.microsoft.com/graph/api/resources/projectparticipation?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [regionalAndLanguageSettings](https://learn.microsoft.com/graph/api/resources/regionalandlanguagesettings?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [shiftPreferences](https://learn.microsoft.com/graph/api/resources/shiftpreferences?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [skillProficiency](https://learn.microsoft.com/graph/api/resources/skillproficiency?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [timeZoneInformation](https://learn.microsoft.com/graph/api/resources/timezoneinformation?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userAccountInformation](https://learn.microsoft.com/graph/api/resources/useraccountinformation?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
- [userSettings](https://learn.microsoft.com/graph/api/resources/usersettings?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
- [webAccount](https://learn.microsoft.com/graph/api/resources/webaccount?view=graph-rest-1.0)
- [workPosition](https://learn.microsoft.com/graph/api/resources/workposition?view=graph-rest-1.0)
- [yomiPersonName](https://learn.microsoft.com/graph/api/resources/yomipersonname?view=graph-rest-1.0)
