# PeopleSettings.Read.All

> Allows the application to read tenant-wide people settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PeopleSettings.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all tenant-wide people settings
- Description: Allows the application to read tenant-wide people settings without a signed-in user.
- ID: ef02f2e7-e22d-4c77-8614-8f765683b86e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read tenant-wide people settings
- Description: Allows the application to read tenant-wide people settings on behalf of the signed-in user.
- ID: ec762c5f-388b-4b16-8693-ac1efbc611bc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/people` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeople, Get-MgBetaAdminPeople |
| GET | `/admin/people/feedSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/people/feedSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/people/itemInsights` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgAdminPeopleItemInsight, Get-MgBetaAdminPeopleItemInsight |
| GET | `/admin/people/namePronunciation` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdminPeopleNamePronunciation |
| GET | `/admin/people/photoUpdateSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdminPeoplePhotoUpdateSetting |
| GET | `/admin/people/profileCardProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfileCardProperty, Get-MgBetaAdminPeopleProfileCardProperty |
| GET | `/admin/people/profileCardProperties/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgAdminPeopleProfileCardProperty, Get-MgBetaAdminPeopleProfileCardProperty |
| GET | `/admin/people/profilePropertySettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfilePropertySetting, Get-MgBetaAdminPeopleProfilePropertySetting |
| GET | `/admin/people/profilePropertySettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfilePropertySetting, Get-MgBetaAdminPeopleProfilePropertySetting |
| GET | `/admin/people/profileSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfileSource, Get-MgBetaAdminPeopleProfileSource |
| GET | `/admin/people/profileSources(sourceId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfileSourceBySourceId, Get-MgBetaAdminPeopleProfileSourceBySourceId |
| GET | `/admin/people/profileSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfileSource, Get-MgBetaAdminPeopleProfileSource |
| GET | `/admin/people/pronouns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeoplePronoun, Get-MgBetaAdminPeoplePronoun |
| GET | `/copilot/settings/people/enhancedpersonalization` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [enhancedPersonalizationSetting](https://learn.microsoft.com/graph/api/resources/enhancedpersonalizationsetting?view=graph-rest-1.0)
- [insightsSettings](https://learn.microsoft.com/graph/api/resources/insightssettings?view=graph-rest-1.0)
- [namePronunciationSettings](https://learn.microsoft.com/graph/api/resources/namepronunciationsettings?view=graph-rest-1.0)
- [peopleAdminSettings](https://learn.microsoft.com/graph/api/resources/peopleadminsettings?view=graph-rest-1.0)
- [photoUpdateSettings](https://learn.microsoft.com/graph/api/resources/photoupdatesettings?view=graph-rest-1.0)
- [profileCardProperty](https://learn.microsoft.com/graph/api/resources/profilecardproperty?view=graph-rest-1.0)
- [profilePropertySetting](https://learn.microsoft.com/graph/api/resources/profilepropertysetting?view=graph-rest-1.0)
- [profileSource](https://learn.microsoft.com/graph/api/resources/profilesource?view=graph-rest-1.0)
- [pronounsSettings](https://learn.microsoft.com/graph/api/resources/pronounssettings?view=graph-rest-1.0)
