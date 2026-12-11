# PeopleSettings.ReadWrite.All

> Allows the application to read and write tenant-wide people settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PeopleSettings.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all tenant-wide people settings
- Description: Allows the application to read and write tenant-wide people settings without a signed-in user.
- ID: b6890674-9dd5-4e42-bb15-5af07f541ae1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write tenant-wide people settings
- Description: Allows the application to read and write tenant-wide people settings on behalf of the signed-in user.
- ID: e67e6727-c080-415e-b521-e3f35d5248e9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (36)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/people` | v1.0, beta | Application, Delegated |  | PeopleSettings.Read.All (Application) | Get-MgAdminPeople, Get-MgBetaAdminPeople |
| POST | `/admin/people/feedSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/people/feedSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/admin/people/feedSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/people/itemInsights` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleItemInsight, Get-MgBetaAdminPeopleItemInsight |
| PATCH | `/admin/people/itemInsights` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgAdminPeopleItemInsight |
| GET | `/admin/people/namePronunciation` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdminPeopleNamePronunciation |
| PATCH | `/admin/people/namePronunciation` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaAdminPeopleNamePronunciation |
| GET | `/admin/people/photoUpdateSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdminPeoplePhotoUpdateSetting |
| PATCH | `/admin/people/photoUpdateSettings` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaAdminPeoplePhotoUpdateSetting |
| DELETE | `/admin/people/photoUpdateSettings` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaAdminPeoplePhotoUpdateSetting |
| GET | `/admin/people/profileCardProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfileCardProperty, Get-MgBetaAdminPeopleProfileCardProperty |
| POST | `/admin/people/profileCardProperties` | v1.0, beta | Delegated | Delegated |  | New-MgAdminPeopleProfileCardProperty, New-MgBetaAdminPeopleProfileCardProperty |
| PATCH | `/admin/people/profileCardProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/admin/people/profileCardProperties/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgAdminPeopleProfileCardProperty, Update-MgBetaAdminPeopleProfileCardProperty |
| DELETE | `/admin/people/profileCardProperties/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgAdminPeopleProfileCardProperty, Remove-MgBetaAdminPeopleProfileCardProperty |
| GET | `/admin/people/profilePropertySettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfilePropertySetting, Get-MgBetaAdminPeopleProfilePropertySetting |
| POST | `/admin/people/profilePropertySettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgAdminPeopleProfilePropertySetting, New-MgBetaAdminPeopleProfilePropertySetting |
| PATCH | `/admin/people/profilePropertySettings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/people/profilePropertySettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfilePropertySetting, Get-MgBetaAdminPeopleProfilePropertySetting |
| PATCH | `/admin/people/profilePropertySettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminPeopleProfilePropertySetting, Update-MgBetaAdminPeopleProfilePropertySetting |
| DELETE | `/admin/people/profilePropertySettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminPeopleProfilePropertySetting, Remove-MgBetaAdminPeopleProfilePropertySetting |
| GET | `/admin/people/profileSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfileSource, Get-MgBetaAdminPeopleProfileSource |
| POST | `/admin/people/profileSources` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgAdminPeopleProfileSource, New-MgBetaAdminPeopleProfileSource |
| PATCH | `/admin/people/profileSources` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/people/profileSources(sourceId='{id}')` | v1.0, beta | Application, Delegated |  | PeopleSettings.Read.All (Application) | Get-MgAdminPeopleProfileSourceBySourceId, Get-MgBetaAdminPeopleProfileSourceBySourceId |
| PATCH | `/admin/people/profileSources(sourceId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminPeopleProfileSourceBySourceId, Update-MgBetaAdminPeopleProfileSourceBySourceId |
| DELETE | `/admin/people/profileSources(sourceId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminPeopleProfileSourceBySourceId, Remove-MgBetaAdminPeopleProfileSourceBySourceId |
| GET | `/admin/people/profileSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeopleProfileSource, Get-MgBetaAdminPeopleProfileSource |
| PATCH | `/admin/people/profileSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminPeopleProfileSource, Update-MgBetaAdminPeopleProfileSource |
| DELETE | `/admin/people/profileSources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminPeopleProfileSource, Remove-MgBetaAdminPeopleProfileSource |
| GET | `/admin/people/pronouns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminPeoplePronoun, Get-MgBetaAdminPeoplePronoun |
| PATCH | `/admin/people/pronouns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminPeoplePronoun, Update-MgBetaAdminPeoplePronoun |
| GET | `/copilot/settings/people/enhancedpersonalization` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/copilot/settings/people/enhancedpersonalization` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/organization/{id}/settings/contactInsights` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaOrganizationSettingContactInsight |

## Data it exposes

- [enhancedPersonalizationSetting](https://learn.microsoft.com/graph/api/resources/enhancedpersonalizationsetting?view=graph-rest-1.0)
- [insightsSettings](https://learn.microsoft.com/graph/api/resources/insightssettings?view=graph-rest-1.0)
- [itemInsights](https://learn.microsoft.com/graph/api/resources/iteminsights?view=graph-rest-1.0)
- [namePronunciationSettings](https://learn.microsoft.com/graph/api/resources/namepronunciationsettings?view=graph-rest-1.0)
- [peopleAdminSettings](https://learn.microsoft.com/graph/api/resources/peopleadminsettings?view=graph-rest-1.0)
- [photoUpdateSettings](https://learn.microsoft.com/graph/api/resources/photoupdatesettings?view=graph-rest-1.0)
- [profileCardAnnotation](https://learn.microsoft.com/graph/api/resources/profilecardannotation?view=graph-rest-1.0)
- [profileCardProperty](https://learn.microsoft.com/graph/api/resources/profilecardproperty?view=graph-rest-1.0)
- [profilePropertySetting](https://learn.microsoft.com/graph/api/resources/profilepropertysetting?view=graph-rest-1.0)
- [profileSource](https://learn.microsoft.com/graph/api/resources/profilesource?view=graph-rest-1.0)
- [profileSourceLocalization](https://learn.microsoft.com/graph/api/resources/profilesourcelocalization?view=graph-rest-1.0)
- [pronounsSettings](https://learn.microsoft.com/graph/api/resources/pronounssettings?view=graph-rest-1.0)
