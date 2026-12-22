# AgentIdUser.ReadWrite.IdentityParentedBy

> Allows the app to create agent users, read and write the full set of profile properties, reports, and managers of agent ID users in your organization, delete and restore agent users under an agent blueprint, and read basic company properties, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AgentIdUser.ReadWrite.IdentityParentedBy.html
Last changed: 2026-12-05 (29 APIs added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read and write full profiles of agent ID users under an agent blueprint
- Description: Allows the app to create agent users, read and update agent ID user profiles, delete and restore agent users under an agent blueprint, and read basic company properties without a signed-in user.
- ID: 4aa6e624-eee0-40ab-bdd8-f9639038a614
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write full profiles of agent ID users under an agent blueprint
- Description: Allows the app to create agent users, read and write the full set of profile properties, reports, and managers of agent ID users in your organization, delete and restore agent users under an agent blueprint, and read basic company properties, on behalf of the signed-in user.
- ID: 52a417d9-0b3c-4466-9a3b-66960de73d74
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (349)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/admin/cloudLicensing/allotments/{id}/assignments/{id}` | beta | Application, Delegated |  |  |  |
| PATCH | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/admin/cloudLicensing/assignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/admin/people/itemInsights` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgAdminPeopleItemInsight, Get-MgBetaAdminPeopleItemInsight |
| POST | `/aiTeammateManagement/aiTeammates` | beta | Delegated | Delegated |  |  |
| GET | `/aiTeammateManagement/lifecycleOperations/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application, Delegated | Delegated |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| POST | `/directoryobjects/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryobjects/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryobjects/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Device.Read.All (Application), User.Read (Delegated) | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| GET | `/groups/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/groups/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/groups/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  |  |  |
| PUT | `/groups/{id}/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Application, Delegated |  |  |  |
| PUT | `/groups/{id}/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/groups/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| GET | `/me` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| POST | `/me/checkmembergroups` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/me/cloudLicensing/assignmentErrors` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignmentErrors/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/assignments` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/me/cloudLicensing/assignments` | beta | Application, Delegated |  |  |  |
| GET | `/me/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/me/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| DELETE | `/me/cloudLicensing/assignments/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| PUT | `/me/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Delegated |  |  |  |
| PUT | `/me/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Delegated |  |  |  |
| POST | `/me/cloudLicensing/assignments/reprocessAssignments` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/cloudLicensing/usageRights` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/createdObjects` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/me/directreports` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| POST | `/me/getmemberobjects` | v1.0, beta | Delegated |  | Application.Read.All (Delegated) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/me/joinedTeams` | v1.0, beta | Delegated |  | Team.ReadBasic.All (Delegated) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/me/licenseDetails` | v1.0, beta | Delegated |  | LicenseAssignment.Read.All (Delegated) | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/me/manager` | v1.0, beta | Delegated |  | User.Read.All (Delegated) | Get-MgUserManager, Get-MgBetaUserManager |
| GET | `/me/ownedObjects` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| GET | `/me/profile` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfile |
| DELETE | `/me/profile` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfile |
| GET | `/me/profile/account` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| POST | `/me/profile/account` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAccount |
| GET | `/me/profile/account/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| PATCH | `/me/profile/account/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAccount |
| DELETE | `/me/profile/account/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAccount |
| GET | `/me/profile/addresses` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| POST | `/me/profile/addresses` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAddress |
| GET | `/me/profile/addresses/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| PATCH | `/me/profile/addresses/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAddress |
| DELETE | `/me/profile/addresses/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAddress |
| GET | `/me/profile/anniversaries` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| POST | `/me/profile/anniversaries` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAnniversary |
| GET | `/me/profile/anniversaries/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| PATCH | `/me/profile/anniversaries/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAnniversary |
| DELETE | `/me/profile/anniversaries/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAnniversary |
| GET | `/me/profile/awards` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| POST | `/me/profile/awards` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAward |
| GET | `/me/profile/awards/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| PATCH | `/me/profile/awards/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAward |
| DELETE | `/me/profile/awards/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAward |
| GET | `/me/profile/certifications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| POST | `/me/profile/certifications` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileCertification |
| GET | `/me/profile/certifications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| PATCH | `/me/profile/certifications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileCertification |
| DELETE | `/me/profile/certifications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileCertification |
| GET | `/me/profile/educationalActivities` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| POST | `/me/profile/educationalActivities` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/educationalActivities/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| PATCH | `/me/profile/educationalActivities/{id}` | beta | Application, Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileEducationalActivity |
| DELETE | `/me/profile/educationalActivities/{id}` | beta | Application, Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileEducationalActivity |
| GET | `/me/profile/emails` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| POST | `/me/profile/emails` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileEmail |
| GET | `/me/profile/emails/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| PATCH | `/me/profile/emails/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileEmail |
| DELETE | `/me/profile/emails/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileEmail |
| GET | `/me/profile/interests` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| POST | `/me/profile/interests` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileInterest |
| GET | `/me/profile/interests/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| PATCH | `/me/profile/interests/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileInterest |
| DELETE | `/me/profile/interests/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileInterest |
| GET | `/me/profile/languages` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| POST | `/me/profile/languages` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileLanguage |
| GET | `/me/profile/languages/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| PATCH | `/me/profile/languages/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileLanguage |
| DELETE | `/me/profile/languages/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileLanguage |
| GET | `/me/profile/names` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| POST | `/me/profile/names` | beta | Delegated |  | User.Read (Delegated) | New-MgBetaUserProfileName |
| GET | `/me/profile/names/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| PATCH | `/me/profile/names/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileName |
| DELETE | `/me/profile/names/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileName |
| GET | `/me/profile/notes` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| POST | `/me/profile/notes` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileNote |
| GET | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| PATCH | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Update-MgBetaUserProfileNote |
| DELETE | `/me/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Remove-MgBetaUserProfileNote |
| GET | `/me/profile/patents` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| POST | `/me/profile/patents` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePatent |
| GET | `/me/profile/patents/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| PATCH | `/me/profile/patents/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePatent |
| DELETE | `/me/profile/patents/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePatent |
| GET | `/me/profile/phones` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| POST | `/me/profile/phones` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePhone |
| GET | `/me/profile/phones/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| PATCH | `/me/profile/phones/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePhone |
| DELETE | `/me/profile/phones/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePhone |
| GET | `/me/profile/positions` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| POST | `/me/profile/positions` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePosition |
| GET | `/me/profile/positions/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| PATCH | `/me/profile/positions/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePosition |
| DELETE | `/me/profile/positions/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePosition |
| GET | `/me/profile/projects` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| POST | `/me/profile/projects` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileProject |
| GET | `/me/profile/projects/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| PATCH | `/me/profile/projects/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileProject |
| DELETE | `/me/profile/projects/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileProject |
| GET | `/me/profile/publications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| POST | `/me/profile/publications` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePublication |
| GET | `/me/profile/publications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| PATCH | `/me/profile/publications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePublication |
| DELETE | `/me/profile/publications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePublication |
| GET | `/me/profile/skills` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| POST | `/me/profile/skills` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileSkill |
| GET | `/me/profile/skills/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| PATCH | `/me/profile/skills/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileSkill |
| DELETE | `/me/profile/skills/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileSkill |
| GET | `/me/profile/webAccounts` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| POST | `/me/profile/webAccounts` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileWebAccount |
| GET | `/me/profile/webAccounts/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| PATCH | `/me/profile/webAccounts/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileWebAccount |
| DELETE | `/me/profile/webAccounts/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileWebAccount |
| GET | `/me/profile/websites` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| POST | `/me/profile/websites` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileWebsite |
| GET | `/me/profile/websites/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| PATCH | `/me/profile/websites/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileWebsite |
| DELETE | `/me/profile/websites/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileWebsite |
| GET | `/me/responsibilities` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/me/responsibilities` | beta | Delegated |  | User.ReadWrite (Delegated) |  |
| GET | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/me/revokeSignInSessions` | v1.0, beta | Delegated |  | User.RevokeSessions.All (Delegated) | Revoke-MgUserSignInSession, Revoke-MgBetaUserSignInSession |
| PATCH | `/me/settings` | v1.0, beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgUserSetting, Update-MgBetaUserSetting |
| GET | `/me/settings/` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserSetting, Get-MgBetaUserSetting |
| GET | `/me/sponsors` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserSponsor, Get-MgBetaUserSponsor |
| POST | `/me/translateExchangeIds` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| PATCH | `/organization/{id}/settings/contactInsights` | beta | Delegated |  | Organization.ReadWrite.All (Delegated) | Update-MgBetaOrganizationSettingContactInsight |
| PATCH | `/organization/{id}/settings/iteminsights` | beta | Delegated |  | Organization.ReadWrite.All (Delegated) | Update-MgBetaOrganizationSettingItemInsight |
| GET | `/organization/{id}/settings/itemInsights` | beta | Delegated |  | User.Read.All (Delegated) | Get-MgBetaOrganizationSettingItemInsight |
| PATCH | `/organization/{id}/settings/peopleinsights` | beta | Delegated |  | Organization.ReadWrite.All (Delegated) | Update-MgBetaOrganizationSettingPersonInsight |
| GET | `/organization/{id}/settings/peopleInsights` | beta | Delegated |  | User.Read.All (Delegated) | Get-MgBetaOrganizationSettingPersonInsight |
| POST | `/organization/{id}/settings/profilecardproperties` | beta | Delegated |  | User.ReadWrite (Delegated) |  |
| PATCH | `/organization/{id}/settings/profilecardproperties/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) |  |
| DELETE | `/organization/{id}/settings/profilecardproperties/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) |  |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| PUT | `/settings/regionalandlanguagesettings` | beta | Application, Delegated |  | User.ReadWrite (Delegated) |  |
| PATCH | `/settings/regionalandlanguagesettings` | beta | Application, Delegated |  | User.ReadWrite (Delegated) |  |
| GET | `/users` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Get-MgUser, Get-MgBetaUser |
| POST | `/users` | v1.0, beta | Application, Delegated |  |  | New-MgUser, New-MgBetaUser |
| GET | `/users/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| PATCH | `/users/{id}` | v1.0, beta | Application, Delegated |  |  | Update-MgUser, Update-MgBetaUser |
| DELETE | `/users/{id}` | v1.0, beta | Application, Delegated |  |  | Remove-MgUser, Remove-MgBetaUser |
| POST | `/users/{id}/assignLicense` | v1.0, beta | Application, Delegated |  | LicenseAssignment.ReadWrite.All (Delegated) | Set-MgUserLicense, Set-MgBetaUserLicense |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| GET | `/users/{id}/cloudLicensing/assignmentErrors` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignmentErrors/{id}` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| POST | `/users/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| PATCH | `/users/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/users/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| PUT | `/users/{id}/cloudLicensing/assignments/{id}/allotment/$ref` | v1.0, beta | Application, Delegated |  |  |  |
| PUT | `/users/{id}/cloudLicensing/assignments/{id}/assignedTo/$ref` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/users/{id}/cloudLicensing/assignments/reprocessAssignments` | beta | Application, Delegated |  |  |  |
| GET | `/users/{id}/cloudLicensing/usageRights` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Application, Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/createdObjects` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserCreatedObject, Get-MgBetaUserCreatedObject |
| GET | `/users/{id}/directReports` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/users/{id}/getTeamsLicensingDetails` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/users/{id}/getTeamsLicensingDetails` | v1.0, beta | Application, Delegated |  |  |  |
| PUT | `/users/{id}/getTeamsLicensingDetails` | v1.0, beta | Application, Delegated |  |  |  |
| PATCH | `/users/{id}/getTeamsLicensingDetails` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/users/{id}/getTeamsLicensingDetails` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/users/{id}/joinedTeams` | v1.0, beta | Delegated |  | Team.ReadBasic.All (Delegated) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/users/{id}/licenseDetails` | v1.0, beta | Delegated |  | LicenseAssignment.Read.All (Delegated) | Get-MgUserLicenseDetail, Get-MgBetaUserLicenseDetail |
| GET | `/users/{id}/manager` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) | Get-MgUserManager, Get-MgBetaUserManager |
| PUT | `/users/{id}/manager` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/users/{id}/manager` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/users/{id}/manager/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/manager/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/users/{id}/manager/$ref` | v1.0, beta | Application, Delegated |  |  | Set-MgUserManagerByRef, Set-MgBetaUserManagerByRef |
| DELETE | `/users/{id}/manager/$ref` | v1.0, beta | Application, Delegated |  |  | Remove-MgUserManagerByRef, Remove-MgBetaUserManagerByRef |
| GET | `/users/{id}/microsoft.graph.agentUser?$select=id,managerApplications` | v1.0 | Application, Delegated |  | User.ReadBasic.All (Application) |  |
| GET | `/users/{id}/ownedObjects` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserOwnedObject, Get-MgBetaUserOwnedObject |
| PUT | `/users/{id}/photo` | v1.0, beta | Application |  | ProfilePhoto.ReadWrite.All (Application) |  |
| PATCH | `/users/{id}/photo` | v1.0, beta | Application |  | ProfilePhoto.ReadWrite.All (Application) |  |
| DELETE | `/users/{id}/photo` | v1.0, beta | Application |  | ProfilePhoto.ReadWrite.All (Application) | Remove-MgUserPhoto, Remove-MgBetaUserPhoto |
| GET | `/users/{id}/profile` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfile |
| DELETE | `/users/{id}/profile` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfile |
| GET | `/users/{id}/profile/account` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| POST | `/users/{id}/profile/account` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/account/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAccount |
| PATCH | `/users/{id}/profile/account/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAccount |
| DELETE | `/users/{id}/profile/account/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAccount |
| GET | `/users/{id}/profile/addresses` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| POST | `/users/{id}/profile/addresses` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/addresses/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAddress |
| PATCH | `/users/{id}/profile/addresses/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAddress |
| DELETE | `/users/{id}/profile/addresses/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAddress |
| GET | `/users/{id}/profile/anniversaries` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| POST | `/users/{id}/profile/anniversaries` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAnniversary |
| PATCH | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAnniversary |
| DELETE | `/users/{id}/profile/anniversaries/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAnniversary |
| GET | `/users/{id}/profile/awards` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| POST | `/users/{id}/profile/awards` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/awards/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileAward |
| PATCH | `/users/{id}/profile/awards/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileAward |
| DELETE | `/users/{id}/profile/awards/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileAward |
| GET | `/users/{id}/profile/certifications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| POST | `/users/{id}/profile/certifications` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/certifications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileCertification |
| PATCH | `/users/{id}/profile/certifications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileCertification |
| DELETE | `/users/{id}/profile/certifications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileCertification |
| GET | `/users/{id}/profile/educationalActivities` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| POST | `/users/{id}/profile/educationalActivities` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/educationalactivities/{id}` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
| PATCH | `/users/{id}/profile/educationalactivities/{id}` | beta | Application, Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileEducationalActivity |
| DELETE | `/users/{id}/profile/educationalactivities/{id}` | beta | Application, Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileEducationalActivity |
| GET | `/users/{id}/profile/emails` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| POST | `/users/{id}/profile/emails` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/emails/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEmail |
| PATCH | `/users/{id}/profile/emails/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileEmail |
| DELETE | `/users/{id}/profile/emails/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileEmail |
| GET | `/users/{id}/profile/interests` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| POST | `/users/{id}/profile/interests` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/interests/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileInterest |
| PATCH | `/users/{id}/profile/interests/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileInterest |
| DELETE | `/users/{id}/profile/interests/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileInterest |
| GET | `/users/{id}/profile/languages` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| POST | `/users/{id}/profile/languages` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/languages/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileLanguage |
| PATCH | `/users/{id}/profile/languages/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileLanguage |
| DELETE | `/users/{id}/profile/languages/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileLanguage |
| GET | `/users/{id}/profile/names` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| POST | `/users/{id}/profile/names` | beta | Delegated |  | User.Read (Delegated) | New-MgBetaUserProfileName |
| GET | `/users/{id}/profile/names/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileName |
| PATCH | `/users/{id}/profile/names/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileName |
| DELETE | `/users/{id}/profile/names/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileName |
| GET | `/users/{id}/profile/notes` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| POST | `/users/{id}/profile/notes` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileNote |
| PATCH | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Update-MgBetaUserProfileNote |
| DELETE | `/users/{id}/profile/notes/{id}` | beta | Delegated |  | User.Read (Delegated) | Remove-MgBetaUserProfileNote |
| GET | `/users/{id}/profile/patents` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| POST | `/users/{id}/profile/patents` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/patents/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePatent |
| PATCH | `/users/{id}/profile/patents/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePatent |
| DELETE | `/users/{id}/profile/patents/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePatent |
| GET | `/users/{id}/profile/phones` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| POST | `/users/{id}/profile/phones` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/phones/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePhone |
| PATCH | `/users/{id}/profile/phones/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePhone |
| DELETE | `/users/{id}/profile/phones/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePhone |
| GET | `/users/{id}/profile/positions` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| POST | `/users/{id}/profile/positions` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/positions/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePosition |
| PATCH | `/users/{id}/profile/positions/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePosition |
| DELETE | `/users/{id}/profile/positions/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePosition |
| GET | `/users/{id}/profile/projects` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| POST | `/users/{id}/profile/projects` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/projects/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileProject |
| PATCH | `/users/{id}/profile/projects/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileProject |
| DELETE | `/users/{id}/profile/projects/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileProject |
| GET | `/users/{id}/profile/publications` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| POST | `/users/{id}/profile/publications` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/publications/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfilePublication |
| PATCH | `/users/{id}/profile/publications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfilePublication |
| DELETE | `/users/{id}/profile/publications/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfilePublication |
| GET | `/users/{id}/profile/skills` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| POST | `/users/{id}/profile/skills` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/skills/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileSkill |
| PATCH | `/users/{id}/profile/skills/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileSkill |
| DELETE | `/users/{id}/profile/skills/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileSkill |
| GET | `/users/{id}/profile/webAccounts` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| POST | `/users/{id}/profile/webAccounts` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebAccount |
| PATCH | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileWebAccount |
| DELETE | `/users/{id}/profile/webAccounts/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileWebAccount |
| GET | `/users/{id}/profile/websites` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| POST | `/users/{id}/profile/websites` | beta | Delegated |  | User.ReadWrite (Delegated) | New-MgBetaUserProfileWebsite |
| GET | `/users/{id}/profile/websites/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileWebsite |
| PATCH | `/users/{id}/profile/websites/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Update-MgBetaUserProfileWebsite |
| DELETE | `/users/{id}/profile/websites/{id}` | beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgBetaUserProfileWebsite |
| POST | `/users/{id}/reprocessLicenseAssignment` | v1.0, beta | Application, Delegated |  |  | Invoke-MgLicenseUser, Invoke-MgBetaLicenseUser |
| GET | `/users/{id}/responsibilities` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/users/{id}/responsibilities` | beta | Delegated |  | User.ReadWrite (Delegated) |  |
| GET | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/users/{id}/revokeSignInSessions` | v1.0, beta | Delegated |  | User.RevokeSessions.All (Delegated) | Revoke-MgUserSignInSession, Revoke-MgBetaUserSignInSession |
| GET | `/users/{id}/settings` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) | Get-MgUserSetting, Get-MgBetaUserSetting |
| PATCH | `/users/{id}/settings` | v1.0, beta | Application, Delegated |  | User.ReadWrite (Delegated) | Update-MgUserSetting, Update-MgBetaUserSetting |
| GET | `/users/{id}/settings/shiftPreferences` | v1.0, beta | Delegated |  | User.Read.All (Delegated) | Get-MgUserSettingShiftPreference, Get-MgBetaUserSettingShiftPreference |
| PUT | `/users/{id}/settings/shiftPreferences` | beta | Delegated |  |  |  |
| PATCH | `/users/{id}/settings/shiftPreferences` | v1.0 | Delegated |  |  | Update-MgUserSettingShiftPreference |
| GET | `/users/{id}/sponsors` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUserSponsor, Get-MgBetaUserSponsor |
| POST | `/users/{id}/sponsors` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/users/{id}/sponsors/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| DELETE | `/users/{id}/sponsors/{id}/$ref` | v1.0, beta | Application, Delegated |  |  | Remove-MgUserSponsorDirectoryObjectByRef, Remove-MgBetaUserSponsorDirectoryObjectByRef |
| POST | `/users/{id}/sponsors/$ref` | v1.0, beta | Application, Delegated |  |  | New-MgUserSponsorByRef, New-MgBetaUserSponsorByRef |
| GET | `/users/{id}/transitiveReports/$count` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgBetaUserTransitiveReportCount |
| POST | `/users/{id}/translateexchangeids` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/users/{id}/usageRights` | beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) |  |
| GET | `/users/delta` | v1.0, beta | Application, Delegated |  | User.Read.All (Application) | Get-MgUserDelta, Get-MgBetaUserDelta |
| POST | `/users/microsoft.graph.agentUser` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |
| GET | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |
| PATCH | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [allotment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-allotment?view=graph-rest-1.0)
- [assignment](https://learn.microsoft.com/graph/api/resources/cloudlicensing-assignment?view=graph-rest-1.0)
- [companyDetail](https://learn.microsoft.com/graph/api/resources/companydetail?view=graph-rest-1.0)
- [convertIdResult](https://learn.microsoft.com/graph/api/resources/convertidresult?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [educationalActivity](https://learn.microsoft.com/graph/api/resources/educationalactivity?view=graph-rest-1.0)
- [educationalActivityDetail](https://learn.microsoft.com/graph/api/resources/educationalactivitydetail?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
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
- [itemPatent](https://learn.microsoft.com/graph/api/resources/itempatent?view=graph-rest-1.0)
- [itemPhone](https://learn.microsoft.com/graph/api/resources/itemphone?view=graph-rest-1.0)
- [itemPublication](https://learn.microsoft.com/graph/api/resources/itempublication?view=graph-rest-1.0)
- [languageProficiency](https://learn.microsoft.com/graph/api/resources/languageproficiency?view=graph-rest-1.0)
- [licenseDetails](https://learn.microsoft.com/graph/api/resources/licensedetails?view=graph-rest-1.0)
- [localeInfo](https://learn.microsoft.com/graph/api/resources/localeinfo?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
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
- [profile](https://learn.microsoft.com/graph/api/resources/profile?view=graph-rest-1.0)
- [projectParticipation](https://learn.microsoft.com/graph/api/resources/projectparticipation?view=graph-rest-1.0)
- [relatedPerson](https://learn.microsoft.com/graph/api/resources/relatedperson?view=graph-rest-1.0)
- [serviceInformation](https://learn.microsoft.com/graph/api/resources/serviceinformation?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [shiftPreferences](https://learn.microsoft.com/graph/api/resources/shiftpreferences?view=graph-rest-1.0)
- [skillProficiency](https://learn.microsoft.com/graph/api/resources/skillproficiency?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userAccountInformation](https://learn.microsoft.com/graph/api/resources/useraccountinformation?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
- [userSettings](https://learn.microsoft.com/graph/api/resources/usersettings?view=graph-rest-1.0)
- [webAccount](https://learn.microsoft.com/graph/api/resources/webaccount?view=graph-rest-1.0)
- [workPosition](https://learn.microsoft.com/graph/api/resources/workposition?view=graph-rest-1.0)
- [yomiPersonName](https://learn.microsoft.com/graph/api/resources/yomipersonname?view=graph-rest-1.0)
