# User.ReadWrite

> Allows the app to read your profile. It also allows the app to update your profile information on your behalf.

Source: https://graphpermissions.merill.net/permission/User.ReadWrite.html
Last changed: 2026-12-05 (26 APIs added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write access to user profile
- Description: Allows the app to read your profile. It also allows the app to update your profile information on your behalf.
- ID: b4e74841-8e56-480b-be8b-910348b18b4c
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## Notes

The *User.ReadWrite* delegated permission allow the app to update the following profile properties for the signed-in user's work or school account:
- aboutMe
- birthday
- hireDate
- interests
- mobilePhone
- mySite
- pastProjects
- photo
- preferredName
- responsibilities
- schools
- skills

## APIs (340)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/people/itemInsights` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgAdminPeopleItemInsight, Get-MgBetaAdminPeopleItemInsight |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/drive/items/{id}/children` | beta | Delegated | Delegated |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| GET | `/me` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| PATCH | `/me` | v1.0, beta | Delegated | Delegated |  | Update-MgUser, Update-MgBetaUser |
| GET | `/me/cloudLicensing/assignmentErrors` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignmentErrors/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignments` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/me/cloudLicensing/assignments` | v1.0, beta | Delegated |  |  |  |
| PATCH | `/me/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| DELETE | `/me/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| PUT | `/me/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Delegated |  |  |  |
| PUT | `/me/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Delegated |  |  |  |
| POST | `/me/cloudLicensing/assignments/reprocessAssignments` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/usageRights` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) |  |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/me/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/me/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) |  |
| GET | `/me/createdObjects` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| DELETE | `/me/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserExtension |
| POST | `/me/invalidateAllRefreshTokens` | beta | Delegated |  | User.RevokeSessions.All (Delegated) | Invoke-MgBetaInvalidateAllUserRefreshToken |
| PUT | `/me/photo` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/photo` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/photo` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserPhoto, Remove-MgBetaUserPhoto |
| GET | `/me/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| DELETE | `/me/photo/$value` | v1.0, beta | Delegated |  | ProfilePhoto.ReadWrite.All (Delegated) | Remove-MgUserPhotoContent, Remove-MgBetaUserPhotoContent |
| GET | `/me/profile` | beta | Delegated | Delegated |  | Get-MgBetaUserProfile |
| DELETE | `/me/profile` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfile |
| GET | `/me/profile/account` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| POST | `/me/profile/account` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAccount |
| GET | `/me/profile/account/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| PATCH | `/me/profile/account/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAccount |
| DELETE | `/me/profile/account/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAccount |
| GET | `/me/profile/addresses` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| POST | `/me/profile/addresses` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAddress |
| GET | `/me/profile/addresses/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| PATCH | `/me/profile/addresses/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAddress |
| DELETE | `/me/profile/addresses/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAddress |
| GET | `/me/profile/anniversaries` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| POST | `/me/profile/anniversaries` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAnniversary |
| GET | `/me/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| PATCH | `/me/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAnniversary |
| DELETE | `/me/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAnniversary |
| GET | `/me/profile/awards` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| POST | `/me/profile/awards` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAward |
| GET | `/me/profile/awards/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| PATCH | `/me/profile/awards/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAward |
| DELETE | `/me/profile/awards/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAward |
| GET | `/me/profile/certifications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| POST | `/me/profile/certifications` | beta | Delegated | Delegated |  | New-MgBetaUserProfileCertification |
| GET | `/me/profile/certifications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| PATCH | `/me/profile/certifications/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileCertification |
| DELETE | `/me/profile/certifications/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileCertification |
| GET | `/me/profile/educationalActivities` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| POST | `/me/profile/educationalActivities` | beta | Delegated | Delegated |  | New-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/educationalActivities/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| PATCH | `/me/profile/educationalActivities/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileEducationalActivity |
| DELETE | `/me/profile/educationalActivities/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/emails` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| POST | `/me/profile/emails` | beta | Delegated | Delegated |  | New-MgBetaUserProfileEmail |
| GET | `/me/profile/emails/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| PATCH | `/me/profile/emails/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileEmail |
| DELETE | `/me/profile/emails/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileEmail |
| GET | `/me/profile/interests` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| POST | `/me/profile/interests` | beta | Delegated | Delegated |  | New-MgBetaUserProfileInterest |
| GET | `/me/profile/interests/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| PATCH | `/me/profile/interests/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileInterest |
| DELETE | `/me/profile/interests/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileInterest |
| GET | `/me/profile/languages` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| POST | `/me/profile/languages` | beta | Delegated | Delegated |  | New-MgBetaUserProfileLanguage |
| GET | `/me/profile/languages/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| PATCH | `/me/profile/languages/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileLanguage |
| DELETE | `/me/profile/languages/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileLanguage |
| GET | `/me/profile/names` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| POST | `/me/profile/names` | beta | Delegated |  | User.Read (Delegated) | New-MgBetaUserProfileName |
| GET | `/me/profile/names/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileName |
| PATCH | `/me/profile/names/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileName |
| DELETE | `/me/profile/names/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileName |
| GET | `/me/profile/notes` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileNote |
| POST | `/me/profile/notes` | beta | Delegated | Delegated |  | New-MgBetaUserProfileNote |
| GET | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| PATCH | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Update-MgBetaUserProfileNote |
| DELETE | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Remove-MgBetaUserProfileNote |
| GET | `/me/profile/patents` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| POST | `/me/profile/patents` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePatent |
| GET | `/me/profile/patents/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| PATCH | `/me/profile/patents/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePatent |
| DELETE | `/me/profile/patents/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePatent |
| GET | `/me/profile/phones` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| POST | `/me/profile/phones` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePhone |
| GET | `/me/profile/phones/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| PATCH | `/me/profile/phones/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePhone |
| DELETE | `/me/profile/phones/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePhone |
| GET | `/me/profile/positions` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| POST | `/me/profile/positions` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePosition |
| GET | `/me/profile/positions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| PATCH | `/me/profile/positions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePosition |
| DELETE | `/me/profile/positions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePosition |
| GET | `/me/profile/projects` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| POST | `/me/profile/projects` | beta | Delegated | Delegated |  | New-MgBetaUserProfileProject |
| GET | `/me/profile/projects/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| PATCH | `/me/profile/projects/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileProject |
| DELETE | `/me/profile/projects/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileProject |
| GET | `/me/profile/publications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| POST | `/me/profile/publications` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePublication |
| GET | `/me/profile/publications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| PATCH | `/me/profile/publications/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePublication |
| DELETE | `/me/profile/publications/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePublication |
| GET | `/me/profile/skills` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| POST | `/me/profile/skills` | beta | Delegated | Delegated |  | New-MgBetaUserProfileSkill |
| GET | `/me/profile/skills/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| PATCH | `/me/profile/skills/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileSkill |
| DELETE | `/me/profile/skills/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileSkill |
| GET | `/me/profile/webAccounts` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| POST | `/me/profile/webAccounts` | beta | Delegated | Delegated |  | New-MgBetaUserProfileWebAccount |
| GET | `/me/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| PATCH | `/me/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileWebAccount |
| DELETE | `/me/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileWebAccount |
| GET | `/me/profile/websites` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| POST | `/me/profile/websites` | beta | Delegated | Delegated |  | New-MgBetaUserProfileWebsite |
| GET | `/me/profile/websites/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| PATCH | `/me/profile/websites/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileWebsite |
| DELETE | `/me/profile/websites/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileWebsite |
| GET | `/me/responsibilities` | beta | Delegated | Delegated |  |  |
| POST | `/me/responsibilities` | beta | Delegated | Delegated |  |  |
| GET | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/me/settings` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSetting, Update-MgBetaUserSetting |
| GET | `/me/settings/contactMergeSuggestions` | beta | Delegated | Delegated |  | Get-MgBetaUserSettingContactMergeSuggestion |
| PATCH | `/me/settings/contactMergeSuggestions` | beta | Delegated | Delegated |  | Update-MgBetaUserSettingContactMergeSuggestion |
| GET | `/me/settings/itemInsights` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingItemInsight, Get-MgBetaUserSettingItemInsight |
| PATCH | `/me/settings/itemInsights` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSettingItemInsight, Update-MgBetaUserSettingItemInsight |
| PUT | `/me/settings/regionalAndLanguageSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListExtension |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension |
| POST | `/me/translateExchangeIds` | v1.0, beta | Delegated |  | User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| POST | `/organization/{id}/settings/profilecardproperties` | beta | Delegated | Delegated |  |  |
| PATCH | `/organization/{id}/settings/profilecardproperties/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/organization/{id}/settings/profilecardproperties/{id}` | beta | Delegated | Delegated |  |  |
| PUT | `/settings/regionalandlanguagesettings` | beta | Delegated | Delegated |  |  |
| PATCH | `/settings/regionalandlanguagesettings` | beta | Delegated | Delegated |  |  |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/users/{id}` | v1.0 | Delegated |  | User.Read (Delegated) | Get-MgUser |
| PATCH | `/users/{id}` | v1.0, beta | Delegated |  |  | Update-MgUser, Update-MgBetaUser |
| GET | `/users/{id}/cloudLicensing/assignmentErrors` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignmentErrors/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignments` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/users/{id}/cloudLicensing/assignments` | v1.0, beta | Delegated |  |  |  |
| PATCH | `/users/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| DELETE | `/users/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| PUT | `/users/{id}/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Delegated |  |  |  |
| PUT | `/users/{id}/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Delegated |  |  |  |
| POST | `/users/{id}/cloudLicensing/assignments/reprocessAssignments` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/usageRights` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) |  |
| POST | `/users/{id}/contacts` | v1.0, beta | Delegated | Delegated |  | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.ReadWrite (Delegated) |  |
| GET | `/users/{id}/createdObjects` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| POST | `/users/{id}/events` | v1.0, beta | Delegated | Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/invalidateAllRefreshTokens` | beta | Delegated |  | User.RevokeSessions.All (Delegated) | Invoke-MgBetaInvalidateAllUserRefreshToken |
| POST | `/users/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/users/{id}/photo` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/photo` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/photo` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserPhoto, Remove-MgBetaUserPhoto |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| DELETE | `/users/{id}/photo/$value` | v1.0, beta | Delegated |  | ProfilePhoto.ReadWrite.All (Delegated) | Remove-MgUserPhotoContent, Remove-MgBetaUserPhotoContent |
| GET | `/users/{id}/profile` | beta | Delegated | Delegated |  | Get-MgBetaUserProfile |
| DELETE | `/users/{id}/profile` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfile |
| GET | `/users/{id}/profile/account` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| POST | `/users/{id}/profile/account` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/account/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAccount |
| PATCH | `/users/{id}/profile/account/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAccount |
| DELETE | `/users/{id}/profile/account/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/addresses` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| POST | `/users/{id}/profile/addresses` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/addresses/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAddress |
| PATCH | `/users/{id}/profile/addresses/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAddress |
| DELETE | `/users/{id}/profile/addresses/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/anniversaries` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| POST | `/users/{id}/profile/anniversaries` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAnniversary |
| PATCH | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAnniversary |
| DELETE | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/awards` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| POST | `/users/{id}/profile/awards` | beta | Delegated | Delegated |  | New-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/awards/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileAward |
| PATCH | `/users/{id}/profile/awards/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileAward |
| DELETE | `/users/{id}/profile/awards/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/certifications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| POST | `/users/{id}/profile/certifications` | beta | Delegated | Delegated |  | New-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/certifications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileCertification |
| PATCH | `/users/{id}/profile/certifications/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileCertification |
| DELETE | `/users/{id}/profile/certifications/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/educationalActivities` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| POST | `/users/{id}/profile/educationalActivities` | beta | Delegated | Delegated |  | New-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/educationalactivities/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEducationalActivity |
| PATCH | `/users/{id}/profile/educationalactivities/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileEducationalActivity |
| DELETE | `/users/{id}/profile/educationalactivities/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/emails` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| POST | `/users/{id}/profile/emails` | beta | Delegated | Delegated |  | New-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/emails/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileEmail |
| PATCH | `/users/{id}/profile/emails/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileEmail |
| DELETE | `/users/{id}/profile/emails/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/interests` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| POST | `/users/{id}/profile/interests` | beta | Delegated | Delegated |  | New-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/interests/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileInterest |
| PATCH | `/users/{id}/profile/interests/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileInterest |
| DELETE | `/users/{id}/profile/interests/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/languages` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| POST | `/users/{id}/profile/languages` | beta | Delegated | Delegated |  | New-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/languages/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileLanguage |
| PATCH | `/users/{id}/profile/languages/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileLanguage |
| DELETE | `/users/{id}/profile/languages/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/names` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| POST | `/users/{id}/profile/names` | beta | Delegated |  | User.Read (Delegated) | New-MgBetaUserProfileName |
| GET | `/users/{id}/profile/names/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileName |
| PATCH | `/users/{id}/profile/names/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileName |
| DELETE | `/users/{id}/profile/names/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileName |
| GET | `/users/{id}/profile/notes` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileNote |
| POST | `/users/{id}/profile/notes` | beta | Delegated | Delegated |  | New-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| PATCH | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Update-MgBetaUserProfileNote |
| DELETE | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Remove-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/patents` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| POST | `/users/{id}/profile/patents` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/patents/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePatent |
| PATCH | `/users/{id}/profile/patents/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePatent |
| DELETE | `/users/{id}/profile/patents/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/phones` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| POST | `/users/{id}/profile/phones` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/phones/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePhone |
| PATCH | `/users/{id}/profile/phones/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePhone |
| DELETE | `/users/{id}/profile/phones/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/positions` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| POST | `/users/{id}/profile/positions` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/positions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePosition |
| PATCH | `/users/{id}/profile/positions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePosition |
| DELETE | `/users/{id}/profile/positions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/projects` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| POST | `/users/{id}/profile/projects` | beta | Delegated | Delegated |  | New-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/projects/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileProject |
| PATCH | `/users/{id}/profile/projects/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileProject |
| DELETE | `/users/{id}/profile/projects/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/publications` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| POST | `/users/{id}/profile/publications` | beta | Delegated | Delegated |  | New-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/publications/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfilePublication |
| PATCH | `/users/{id}/profile/publications/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfilePublication |
| DELETE | `/users/{id}/profile/publications/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/skills` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| POST | `/users/{id}/profile/skills` | beta | Delegated | Delegated |  | New-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/skills/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileSkill |
| PATCH | `/users/{id}/profile/skills/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileSkill |
| DELETE | `/users/{id}/profile/skills/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/webAccounts` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| POST | `/users/{id}/profile/webAccounts` | beta | Delegated | Delegated |  | New-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebAccount |
| PATCH | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileWebAccount |
| DELETE | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/websites` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| POST | `/users/{id}/profile/websites` | beta | Delegated | Delegated |  | New-MgBetaUserProfileWebsite |
| GET | `/users/{id}/profile/websites/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserProfileWebsite |
| PATCH | `/users/{id}/profile/websites/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserProfileWebsite |
| DELETE | `/users/{id}/profile/websites/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserProfileWebsite |
| GET | `/users/{id}/responsibilities` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/responsibilities` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/users/{id}/retryServiceProvisioning` | v1.0, beta | Delegated | Delegated |  | Invoke-MgRetryUserServiceProvisioning, Invoke-MgBetaRetryUserServiceProvisioning |
| PATCH | `/users/{id}/settings` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSetting, Update-MgBetaUserSetting |
| GET | `/users/{id}/settings/contactmergesuggestions` | beta | Delegated | Delegated |  | Get-MgBetaUserSettingContactMergeSuggestion |
| PATCH | `/users/{id}/settings/contactmergesuggestions` | beta | Delegated | Delegated |  | Update-MgBetaUserSettingContactMergeSuggestion |
| GET | `/users/{id}/settings/itemInsights` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingItemInsight, Get-MgBetaUserSettingItemInsight |
| PATCH | `/users/{id}/settings/itemInsights` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSettingItemInsight, Update-MgBetaUserSettingItemInsight |
| PUT | `/users/{id}/settings/regionalAndLanguageSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/tasks/lists` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |
| POST | `/users/{id}/translateexchangeids` | v1.0, beta | Delegated |  | User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/users/{id}/usageRights` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Delegated |  | User.ReadBasic.All (Delegated) |  |
| POST | `/users/validatePassword` | beta | Delegated | Delegated |  | Test-MgBetaUserPassword |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [cloudLicensing usageRight](https://learn.microsoft.com/graph/api/resources/cloudlicensing-usageright?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [companyDetail](https://learn.microsoft.com/graph/api/resources/companydetail?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactMergeSuggestions](https://learn.microsoft.com/graph/api/resources/contactmergesuggestions?view=graph-rest-1.0)
- [convertIdResult](https://learn.microsoft.com/graph/api/resources/convertidresult?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [educationalActivity](https://learn.microsoft.com/graph/api/resources/educationalactivity?view=graph-rest-1.0)
- [educationalActivityDetail](https://learn.microsoft.com/graph/api/resources/educationalactivitydetail?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [GeoCoordinates](https://learn.microsoft.com/graph/api/resources/geocoordinates?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/identityset?view=graph-rest-1.0)
- [inferenceData](https://learn.microsoft.com/graph/api/resources/inferencedata?view=graph-rest-1.0)
- [insightsSettings](https://learn.microsoft.com/graph/api/resources/insightssettings?view=graph-rest-1.0)
- [institutionData](https://learn.microsoft.com/graph/api/resources/institutiondata?view=graph-rest-1.0)
- [itemAddress](https://learn.microsoft.com/graph/api/resources/itemaddress?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [itemEmail](https://learn.microsoft.com/graph/api/resources/itememail?view=graph-rest-1.0)
- [itemFacet](https://learn.microsoft.com/graph/api/resources/itemfacet?view=graph-rest-1.0)
- [itemInsights](https://learn.microsoft.com/graph/api/resources/iteminsights?view=graph-rest-1.0)
- [itemPatent](https://learn.microsoft.com/graph/api/resources/itempatent?view=graph-rest-1.0)
- [itemPhone](https://learn.microsoft.com/graph/api/resources/itemphone?view=graph-rest-1.0)
- [itemPublication](https://learn.microsoft.com/graph/api/resources/itempublication?view=graph-rest-1.0)
- [languageProficiency](https://learn.microsoft.com/graph/api/resources/languageproficiency?view=graph-rest-1.0)
- [localeInfo](https://learn.microsoft.com/graph/api/resources/localeinfo?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [objectIdentity](https://learn.microsoft.com/graph/api/resources/objectidentity?view=graph-rest-1.0)
- [onPremisesExtensionAttributes](https://learn.microsoft.com/graph/api/resources/onpremisesextensionattributes?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [passwordValidationInformation](https://learn.microsoft.com/graph/api/resources/passwordvalidationinformation?view=graph-rest-1.0)
- [personAnniversary](https://learn.microsoft.com/graph/api/resources/personanniversary?view=graph-rest-1.0)
- [personAnnotation](https://learn.microsoft.com/graph/api/resources/personannotation?view=graph-rest-1.0)
- [personAward](https://learn.microsoft.com/graph/api/resources/personaward?view=graph-rest-1.0)
- [personCertification](https://learn.microsoft.com/graph/api/resources/personcertification?view=graph-rest-1.0)
- [personDataSource](https://learn.microsoft.com/graph/api/resources/persondatasource?view=graph-rest-1.0)
- [personInterest](https://learn.microsoft.com/graph/api/resources/personinterest?view=graph-rest-1.0)
- [personName](https://learn.microsoft.com/graph/api/resources/personname?view=graph-rest-1.0)
- [personResponsibility](https://learn.microsoft.com/graph/api/resources/personresponsibility?view=graph-rest-1.0)
- [personWebsite](https://learn.microsoft.com/graph/api/resources/personwebsite?view=graph-rest-1.0)
- [physicalAddress](https://learn.microsoft.com/graph/api/resources/physicaladdress?view=graph-rest-1.0)
- [positionDetail](https://learn.microsoft.com/graph/api/resources/positiondetail?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [profile](https://learn.microsoft.com/graph/api/resources/profile?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [projectParticipation](https://learn.microsoft.com/graph/api/resources/projectparticipation?view=graph-rest-1.0)
- [regionalAndLanguageSettings](https://learn.microsoft.com/graph/api/resources/regionalandlanguagesettings?view=graph-rest-1.0)
- [relatedPerson](https://learn.microsoft.com/graph/api/resources/relatedperson?view=graph-rest-1.0)
- [serviceInformation](https://learn.microsoft.com/graph/api/resources/serviceinformation?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [skillProficiency](https://learn.microsoft.com/graph/api/resources/skillproficiency?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userAccountInformation](https://learn.microsoft.com/graph/api/resources/useraccountinformation?view=graph-rest-1.0)
- [userInsightsSettings](https://learn.microsoft.com/graph/api/resources/userinsightssettings?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
- [userSettings](https://learn.microsoft.com/graph/api/resources/usersettings?view=graph-rest-1.0)
- [webAccount](https://learn.microsoft.com/graph/api/resources/webaccount?view=graph-rest-1.0)
- [workPosition](https://learn.microsoft.com/graph/api/resources/workposition?view=graph-rest-1.0)
- [yomiPersonName](https://learn.microsoft.com/graph/api/resources/yomipersonname?view=graph-rest-1.0)
