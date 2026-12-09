# User.ReadBasic.All

> Allows the app to read a basic set of profile properties of other users in your organization on behalf of the signed-in user. This includes display name, first and last name, email address and photo.

Source: https://graphpermissions.merill.net/permission/User.ReadBasic.All.html
Last changed: 2026-12-05 (6 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all users' basic profiles
- Description: Allows the app to read a basic set of profile properties of other users in your organization without a signed-in user. Includes display name, first and last name, email address, open extensions, and photo.
- ID: 97235f07-e226-4f63-ace3-39588e11d3a1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' basic profiles
- Description: Allows the app to read a basic set of profile properties of other users in your organization on behalf of the signed-in user. This includes display name, first and last name, email address and photo.
- ID: b340eb25-3456-403f-be2f-af7a0d370277
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

The *User.ReadBasic.All* permission constrains app access to reading a limited set of properties for other users' work or school accounts. This basic profile includes only the following properties:

- displayName
- givenName
- id
- mail
- photo
- securityIdentifier
- surname
- userPrincipalName

## APIs (143)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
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
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/me` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/me/deleteddatetime` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/directReports` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| GET | `/me/findRoomLists` | beta | Delegated |  | User.Read (Delegated) | Find-MgBetaUserRoomList |
| GET | `/me/findRooms` | beta | Delegated |  | User.Read (Delegated) | Find-MgBetaUserRoom |
| GET | `/me/findrooms(roomlist={id})` | beta | Delegated | Delegated |  |  |
| GET | `/me/outlook/supportedLanguages` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgSupportedUserOutlookLanguage, Invoke-MgBetaSupportedUserOutlookLanguage |
| GET | `/me/outlook/supportedTimeZones` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgTimeUserOutlook, Invoke-MgBetaTimeUserOutlook |
| GET | `/me/outlook/supportedTimeZones(TimeZoneStandard=microsoft.graph.timeZoneStandard'{id}')` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/photo` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/me/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/me/photos` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/me/photos/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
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
| GET | `/me/profile/educationalActivities/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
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
| GET | `/me/responsibilities` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/me/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/me/translateExchangeIds` | v1.0, beta | Delegated | Delegated |  | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/users` | v1.0, beta | Delegated | Delegated |  | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0 | Delegated | Delegated |  | Get-MgUser |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/users/{id}/directReports` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDirectReport, Get-MgBetaUserDirectReport |
| GET | `/users/{id}/findRoomLists` | beta | Delegated | Delegated |  | Find-MgBetaUserRoomList |
| GET | `/users/{id}/findRooms` | beta | Delegated | Delegated |  | Find-MgBetaUserRoom |
| GET | `/users/{id}/findrooms(roomlist={id})` | beta | Application, Delegated | Delegated | User.Read.All (Application) |  |
| GET | `/users/{id}/microsoft.graph.agentUser?$select=id,managerApplications` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/outlook/supportedLanguages` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgSupportedUserOutlookLanguage, Invoke-MgBetaSupportedUserOutlookLanguage |
| GET | `/users/{id}/outlook/supportedTimeZones` | v1.0, beta | Delegated |  | User.Read (Delegated) | Invoke-MgTimeUserOutlook, Invoke-MgBetaTimeUserOutlook |
| GET | `/users/{id}/outlook/supportedTimeZones(TimeZoneStandard=microsoft.graph.timeZoneStandard'{id}')` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/photo` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application), User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Delegated |  | Contacts.Read (Delegated) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/users/{id}/photos` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application), User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photos/{id}` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application), User.Read (Delegated) |  |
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
| GET | `/users/{id}/profile/educationalactivities/{id}` | beta | Delegated |  | User.Read (Delegated) | Get-MgBetaUserProfileEducationalActivity |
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
| GET | `/users/{id}/responsibilities` | beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| PATCH | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| DELETE | `/users/{id}/responsibilities/{id}` | beta | Delegated |  | User.Read (Delegated) |  |
| POST | `/users/{id}/translateexchangeids` | v1.0, beta | Delegated | Delegated |  | Invoke-MgTranslateUserExchangeId, Invoke-MgBetaTranslateUserExchangeId |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [convertIdResult](https://learn.microsoft.com/graph/api/resources/convertidresult?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [educationalActivity](https://learn.microsoft.com/graph/api/resources/educationalactivity?view=graph-rest-1.0)
- [emailAddress](https://learn.microsoft.com/graph/api/resources/emailaddress?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [inferenceData](https://learn.microsoft.com/graph/api/resources/inferencedata?view=graph-rest-1.0)
- [itemAddress](https://learn.microsoft.com/graph/api/resources/itemaddress?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [itemEmail](https://learn.microsoft.com/graph/api/resources/itememail?view=graph-rest-1.0)
- [itemFacet](https://learn.microsoft.com/graph/api/resources/itemfacet?view=graph-rest-1.0)
- [itemPatent](https://learn.microsoft.com/graph/api/resources/itempatent?view=graph-rest-1.0)
- [itemPhone](https://learn.microsoft.com/graph/api/resources/itemphone?view=graph-rest-1.0)
- [itemPublication](https://learn.microsoft.com/graph/api/resources/itempublication?view=graph-rest-1.0)
- [languageProficiency](https://learn.microsoft.com/graph/api/resources/languageproficiency?view=graph-rest-1.0)
- [localeInfo](https://learn.microsoft.com/graph/api/resources/localeinfo?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [personAnniversary](https://learn.microsoft.com/graph/api/resources/personanniversary?view=graph-rest-1.0)
- [personAnnotation](https://learn.microsoft.com/graph/api/resources/personannotation?view=graph-rest-1.0)
- [personAward](https://learn.microsoft.com/graph/api/resources/personaward?view=graph-rest-1.0)
- [personCertification](https://learn.microsoft.com/graph/api/resources/personcertification?view=graph-rest-1.0)
- [personInterest](https://learn.microsoft.com/graph/api/resources/personinterest?view=graph-rest-1.0)
- [personName](https://learn.microsoft.com/graph/api/resources/personname?view=graph-rest-1.0)
- [personResponsibility](https://learn.microsoft.com/graph/api/resources/personresponsibility?view=graph-rest-1.0)
- [personWebsite](https://learn.microsoft.com/graph/api/resources/personwebsite?view=graph-rest-1.0)
- [profile](https://learn.microsoft.com/graph/api/resources/profile?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [projectParticipation](https://learn.microsoft.com/graph/api/resources/projectparticipation?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [skillProficiency](https://learn.microsoft.com/graph/api/resources/skillproficiency?view=graph-rest-1.0)
- [timeZoneInformation](https://learn.microsoft.com/graph/api/resources/timezoneinformation?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userAccountInformation](https://learn.microsoft.com/graph/api/resources/useraccountinformation?view=graph-rest-1.0)
- [webAccount](https://learn.microsoft.com/graph/api/resources/webaccount?view=graph-rest-1.0)
- [workPosition](https://learn.microsoft.com/graph/api/resources/workposition?view=graph-rest-1.0)
- [yomiPersonName](https://learn.microsoft.com/graph/api/resources/yomipersonname?view=graph-rest-1.0)
