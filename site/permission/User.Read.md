# User.Read

> Allows users to sign-in to the app, and allows the app to read the profile of signed-in users. It also allows the app to read basic company information of signed-in users.

Source: https://graphpermissions.merill.net/permission/User.Read.html
Last changed: 2026-12-05 (21 APIs added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Sign in and read user profile
- Description: Allows users to sign-in to the app, and allows the app to read the profile of signed-in users. It also allows the app to read basic company information of signed-in users.
- ID: e1fe6dd8-ba31-4d61-89e7-88639da4683d
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

The *User.Read* permission also allows an app to read the basic company information of the signed-in user for a work or school account through the [organization resource](https://docs.microsoft.com/graph/api/resources/organization). Information in the following properties is available: **id**, **displayName**, and **verifiedDomains**.

## APIs (238)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/people/itemInsights` | v1.0, beta | Delegated | Delegated |  | Get-MgAdminPeopleItemInsight, Get-MgBetaAdminPeopleItemInsight |
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Delegated |  |  | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Delegated |  |  | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Delegated |  |  | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Delegated |  |  | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Delegated | Delegated |  | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Delegated | Delegated |  | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/education/me/user` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMeUser, Get-MgBetaEducationMeUser |
| GET | `/education/users/{id}/user` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Delegated |  |  | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Delegated |  |  | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/me` | v1.0, beta | Delegated | Delegated |  | Get-MgUser, Get-MgBetaUser |
| GET | `/me/accessibleTenants` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/agentSignInSessions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/agentSignInSessions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/analytics/settings` | beta | Delegated | Delegated |  |  |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  |  | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/me/cloudLicensing/assignmentErrors` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/assignmentErrors/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/assignments` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/usageRights` | beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/waitingMembers` | beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/me/createdObjects` | v1.0, beta | Delegated | Delegated |  | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/me/directReports` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| GET | `/me/drive` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/me/drives` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDrive, Get-MgBetaUserDrive |
| GET | `/me/exportpersonaldata` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/extensions` | v1.0, beta | Delegated | Delegated |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| GET | `/me/findmeetingtimes` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/findRoomLists` | beta | Delegated | Delegated |  | Find-MgBetaUserRoomList |
| GET | `/me/findRooms` | beta | Delegated | Delegated |  | Find-MgBetaUserRoom |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  |  | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/me/licenseDetails` | v1.0, beta | Delegated |  |  | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/me/memberOf` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/memberof/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/me/onenote` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenote, Get-MgBetaUserOnenote |
| GET | `/me/outlook` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/outlook/supportedLanguages` | v1.0, beta | Delegated | Delegated |  | Invoke-MgSupportedUserOutlookLanguage, Invoke-MgBetaSupportedUserOutlookLanguage |
| GET | `/me/outlook/supportedTimeZones` | v1.0, beta | Delegated | Delegated |  | Invoke-MgTimeUserOutlook, Invoke-MgBetaTimeUserOutlook |
| GET | `/me/outlook/supportedTimeZones(TimeZoneStandard=microsoft.graph.timeZoneStandard'{id}')` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/ownedDevices` | v1.0 | Delegated | Delegated |  | Get-MgUserOwnedDevice |
| GET | `/me/ownedObjects` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/me/photo` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/me/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/me/photos` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/me/photos/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/profile` | beta | Delegated | Delegated |  | Get-MgBetaUserProfile |
| GET | `/me/profile/account` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| GET | `/me/profile/account/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| GET | `/me/profile/addresses` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| GET | `/me/profile/addresses/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| GET | `/me/profile/anniversaries` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| GET | `/me/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| GET | `/me/profile/awards` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| GET | `/me/profile/awards/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| GET | `/me/profile/certifications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| GET | `/me/profile/certifications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| GET | `/me/profile/educationalActivities` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/educationalActivities/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/emails` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| GET | `/me/profile/emails/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| GET | `/me/profile/interests` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| GET | `/me/profile/interests/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| GET | `/me/profile/languages` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| GET | `/me/profile/languages/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| GET | `/me/profile/names` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileName |
| POST | `/me/profile/names` | beta | Delegated | Delegated |  | New-MgBetaUserProfileName |
| GET | `/me/profile/names/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileName |
| GET | `/me/profile/notes` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileNote |
| GET | `/me/profile/notes/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileNote |
| PATCH | `/me/profile/notes/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileNote |
| DELETE | `/me/profile/notes/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileNote |
| GET | `/me/profile/patents` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| GET | `/me/profile/patents/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| GET | `/me/profile/phones` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| GET | `/me/profile/phones/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| GET | `/me/profile/positions` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| GET | `/me/profile/positions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| GET | `/me/profile/projects` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| GET | `/me/profile/projects/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| GET | `/me/profile/publications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| GET | `/me/profile/publications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| GET | `/me/profile/skills` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| GET | `/me/profile/skills/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| GET | `/me/profile/webAccounts` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| GET | `/me/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| GET | `/me/profile/websites` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| GET | `/me/profile/websites/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| GET | `/me/registeredDevices` | v1.0, beta | Delegated | Delegated |  | Get-MgUserRegisteredDevice, Get-MgBetaUserRegisteredDevice |
| GET | `/me/responsibilities` | beta | Delegated | Delegated |  |  |
| GET | `/me/responsibilities/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/responsibilities/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/responsibilities/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/settings/` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSetting, Get-MgBetaUserSetting |
| GET | `/me/settings/contactMergeSuggestions` | beta | Delegated | Delegated |  | Get-MgBetaUserSettingContactMergeSuggestion |
| GET | `/me/settings/itemInsights` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingItemInsight, Get-MgBetaUserSettingItemInsight |
| GET | `/me/settings/regionalAndLanguageSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserSettingRegionalAndLanguageSetting |
| GET | `/me/sponsorOf` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSponsorOf, Get-MgBetaUserSponsorOf |
| GET | `/me/sponsors` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSponsor, Get-MgBetaUserSponsor |
| GET | `/me/transitiveMemberOf` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| POST | `/me/translateExchangeIds` | v1.0, beta | Delegated |  | User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/networkaccess/tls/trustedCertificateAuthorities` | beta | Delegated | Delegated |  |  |
| GET | `/networkaccess/tls/trustedCertificateAuthorities/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/organization` | v1.0, beta | Delegated |  |  | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Delegated |  |  | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}/branding` | v1.0, beta | Delegated | Delegated |  | Get-MgOrganizationBranding, Get-MgBetaOrganizationBranding |
| GET | `/organization/{id}/branding/localizations` | v1.0, beta | Delegated | Delegated |  | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| GET | `/organization/{id}/settings` | beta | Delegated | Delegated |  | Get-MgBetaOrganizationSetting |
| GET | `/organization/{id}/settings/profilecardproperties` | beta | Delegated | Delegated |  |  |
| GET | `/organization/{id}/settings/profilecardproperties/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/schemaExtensions` | v1.0, beta | Delegated | Delegated |  | Get-MgSchemaExtension, Get-MgBetaSchemaExtension |
| GET | `/schemaExtensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSchemaExtension, Get-MgBetaSchemaExtension |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/servicePrincipals/{id}/appRoleAssignments/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Delegated |  |  | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Delegated |  |  | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| GET | `/settings/regionalandlanguagesettings` | beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/users/{id}` | v1.0 | Delegated | Delegated |  | Get-MgUser |
| GET | `/users/{id}/analytics/settings` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Delegated |  |  | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/users/{id}/cloudLicensing/assignmentErrors` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/assignmentErrors/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/assignments` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/usageRights` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/users/{id}/createdObjects` | v1.0, beta | Delegated | Delegated |  | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/users/{id}/deleteddatetime` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/directReports` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| GET | `/users/{id}/findRoomLists` | beta | Delegated | Delegated |  | Find-MgBetaUserRoomList |
| GET | `/users/{id}/findRooms` | beta | Delegated | Delegated |  | Find-MgBetaUserRoom |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Delegated |  |  | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/users/{id}/licenseDetails` | v1.0, beta | Delegated |  |  | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/users/{id}/licenseDetails/getTeamsLicensingDetails` | v1.0, beta | Delegated | Delegated |  | Get-MgUserLicenseDetailTeamLicensingDetail, Get-MgBetaUserLicenseDetailTeamLicensingDetail |
| GET | `/users/{id}/memberOf` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/users/{id}/memberof/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMemberOf, Get-MgBetaUserMemberOf |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/outlook/supportedLanguages` | v1.0, beta | Delegated | Delegated |  | Invoke-MgSupportedUserOutlookLanguage, Invoke-MgBetaSupportedUserOutlookLanguage |
| GET | `/users/{id}/outlook/supportedTimeZones` | v1.0, beta | Delegated | Delegated |  | Invoke-MgTimeUserOutlook, Invoke-MgBetaTimeUserOutlook |
| GET | `/users/{id}/outlook/supportedTimeZones(TimeZoneStandard=microsoft.graph.timeZoneStandard'{id}')` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/ownedDevices` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOwnedDevice, Get-MgBetaUserOwnedDevice |
| GET | `/users/{id}/ownedObjects` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/users/{id}/photo` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/users/{id}/photos` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photos/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/profile` | beta | Delegated | Delegated |  | Get-MgBetaUserProfile |
| GET | `/users/{id}/profile/account` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/account/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/addresses` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/addresses/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/anniversaries` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/awards` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/awards/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/certifications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/certifications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/educationalActivities` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/educationalactivities/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/emails` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/emails/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/interests` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/interests/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/languages` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/languages/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/names` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileName |
| POST | `/users/{id}/profile/names` | beta | Delegated | Delegated |  | New-MgBetaUserProfileName |
| GET | `/users/{id}/profile/names/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileName |
| GET | `/users/{id}/profile/notes` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/notes/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileNote |
| PATCH | `/users/{id}/profile/notes/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileNote |
| DELETE | `/users/{id}/profile/notes/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/patents` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/patents/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/phones` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/phones/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/positions` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/positions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/projects` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/projects/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/publications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/publications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/skills` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/skills/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/webAccounts` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/websites` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| GET | `/users/{id}/profile/websites/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| GET | `/users/{id}/registeredDevices` | v1.0, beta | Delegated | Delegated |  | Get-MgUserRegisteredDevice, Get-MgBetaUserRegisteredDevice |
| GET | `/users/{id}/responsibilities` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/responsibilities/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/responsibilities/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/responsibilities/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/settings/contactmergesuggestions` | beta | Delegated | Delegated |  | Get-MgBetaUserSettingContactMergeSuggestion |
| GET | `/users/{id}/settings/itemInsights` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingItemInsight, Get-MgBetaUserSettingItemInsight |
| GET | `/users/{id}/settings/regionalAndLanguageSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserSettingRegionalAndLanguageSetting |
| GET | `/users/{id}/sponsorOf` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSponsorOf, Get-MgBetaUserSponsorOf |
| GET | `/users/{id}/sponsors` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSponsor, Get-MgBetaUserSponsor |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |
| GET | `/users/{id}/transitiveMemberOf` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTransitiveMemberOf, Get-MgBetaUserTransitiveMemberOf |
| GET | `/users/{id}/transitiveReports/$count` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserTransitiveReportCount |
| POST | `/users/{id}/translateexchangeids` | v1.0, beta | Delegated |  | User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/users/{id}/usageRights` | beta | Delegated | Delegated |  |  |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Delegated |  | User.ReadBasic.All (Delegated) |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactMergeSuggestions](https://learn.microsoft.com/graph/api/resources/contactmergesuggestions?view=graph-rest-1.0)
- [convertIdResult](https://learn.microsoft.com/graph/api/resources/convertidresult?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [educationalActivity](https://learn.microsoft.com/graph/api/resources/educationalactivity?view=graph-rest-1.0)
- [emailAddress](https://learn.microsoft.com/graph/api/resources/emailaddress?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [inferenceData](https://learn.microsoft.com/graph/api/resources/inferencedata?view=graph-rest-1.0)
- [insightsSettings](https://learn.microsoft.com/graph/api/resources/insightssettings?view=graph-rest-1.0)
- [itemAddress](https://learn.microsoft.com/graph/api/resources/itemaddress?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [itemEmail](https://learn.microsoft.com/graph/api/resources/itememail?view=graph-rest-1.0)
- [itemFacet](https://learn.microsoft.com/graph/api/resources/itemfacet?view=graph-rest-1.0)
- [itemInsights](https://learn.microsoft.com/graph/api/resources/iteminsights?view=graph-rest-1.0)
- [itemPatent](https://learn.microsoft.com/graph/api/resources/itempatent?view=graph-rest-1.0)
- [itemPhone](https://learn.microsoft.com/graph/api/resources/itemphone?view=graph-rest-1.0)
- [itemPublication](https://learn.microsoft.com/graph/api/resources/itempublication?view=graph-rest-1.0)
- [languageProficiency](https://learn.microsoft.com/graph/api/resources/languageproficiency?view=graph-rest-1.0)
- [licenseDetails](https://learn.microsoft.com/graph/api/resources/licensedetails?view=graph-rest-1.0)
- [localeInfo](https://learn.microsoft.com/graph/api/resources/localeinfo?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [organizationalBranding](https://learn.microsoft.com/graph/api/resources/organizationalbranding?view=graph-rest-1.0)
- [organizationalBrandingLocalization](https://learn.microsoft.com/graph/api/resources/organizationalbrandinglocalization?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [personAnniversary](https://learn.microsoft.com/graph/api/resources/personanniversary?view=graph-rest-1.0)
- [personAnnotation](https://learn.microsoft.com/graph/api/resources/personannotation?view=graph-rest-1.0)
- [personAward](https://learn.microsoft.com/graph/api/resources/personaward?view=graph-rest-1.0)
- [personCertification](https://learn.microsoft.com/graph/api/resources/personcertification?view=graph-rest-1.0)
- [personInterest](https://learn.microsoft.com/graph/api/resources/personinterest?view=graph-rest-1.0)
- [personName](https://learn.microsoft.com/graph/api/resources/personname?view=graph-rest-1.0)
- [personResponsibility](https://learn.microsoft.com/graph/api/resources/personresponsibility?view=graph-rest-1.0)
- [personWebsite](https://learn.microsoft.com/graph/api/resources/personwebsite?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [profile](https://learn.microsoft.com/graph/api/resources/profile?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [projectParticipation](https://learn.microsoft.com/graph/api/resources/projectparticipation?view=graph-rest-1.0)
- [regionalAndLanguageSettings](https://learn.microsoft.com/graph/api/resources/regionalandlanguagesettings?view=graph-rest-1.0)
- [schemaextension](https://learn.microsoft.com/graph/api/resources/schemaextension?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [settings](https://learn.microsoft.com/graph/api/resources/settings?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [skillProficiency](https://learn.microsoft.com/graph/api/resources/skillproficiency?view=graph-rest-1.0)
- [teamsLicensingDetails](https://learn.microsoft.com/graph/api/resources/teamslicensingdetails?view=graph-rest-1.0)
- [timeZoneInformation](https://learn.microsoft.com/graph/api/resources/timezoneinformation?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userAccountInformation](https://learn.microsoft.com/graph/api/resources/useraccountinformation?view=graph-rest-1.0)
- [userInsightsSettings](https://learn.microsoft.com/graph/api/resources/userinsightssettings?view=graph-rest-1.0)
- [userSettings](https://learn.microsoft.com/graph/api/resources/usersettings?view=graph-rest-1.0)
- [webAccount](https://learn.microsoft.com/graph/api/resources/webaccount?view=graph-rest-1.0)
- [workPosition](https://learn.microsoft.com/graph/api/resources/workposition?view=graph-rest-1.0)
- [yomiPersonName](https://learn.microsoft.com/graph/api/resources/yomipersonname?view=graph-rest-1.0)
