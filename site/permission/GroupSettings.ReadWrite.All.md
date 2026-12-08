# GroupSettings.ReadWrite.All

> Allows the app to create, read, update, and delete on the list of tenant-level or group-specific group settings objects that you have access to in the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/GroupSettings.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all group settings
- Description: Allows the app to create, read, update, and delete on the list of tenant-level or group-specific group settings objects, without a signed-in user.
- ID: 546168c3-1183-4281-9491-fafb24dea37e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all group settings that user can access
- Description: Allows the app to create, read, update, and delete on the list of tenant-level or group-specific group settings objects that you have access to in the organization, on behalf of the signed-in user.
- ID: c1691a6d-99e2-4cfa-b4b5-9e4d67dc0f36
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directorySettingTemplates` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySettingTemplate |
| GET | `/directorySettingTemplates/{id}` | beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgBetaDirectorySettingTemplate |
| GET | `/group/{id}/settings` | beta | Application | Application |  |  |
| GET | `/groups/{id}/settings` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| POST | `/groups/{id}/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgGroupSetting, New-MgBetaGroupSetting |
| GET | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| POST | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroupSetting, Update-MgBetaGroupSetting |
| DELETE | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupSetting, Remove-MgBetaGroupSetting |
| GET | `/groupSettings` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/groupSettings` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/groupSettings/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/groupSettings/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/groupSettings/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/groupSettingTemplates` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSettingTemplateGroupSettingTemplate |
| GET | `/groupSettingTemplates/{id}` | v1.0 | Application, Delegated |  | GroupSettings.Read.All (Application) | Get-MgGroupSettingTemplateGroupSettingTemplate |
| GET | `/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectorySetting |
| POST | `/settings` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectorySetting |
| GET | `/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectorySetting |
| PATCH | `/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectorySetting |
| DELETE | `/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectorySetting |

## Data it exposes

- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [directorySettingTemplate](https://learn.microsoft.com/graph/api/resources/directorysettingtemplate?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupSetting](https://learn.microsoft.com/graph/api/resources/groupsetting?view=graph-rest-1.0)
- [groupSettingTemplate](https://learn.microsoft.com/graph/api/resources/groupsettingtemplate?view=graph-rest-1.0)
- [settingValue](https://learn.microsoft.com/graph/api/resources/settingvalue?view=graph-rest-1.0)
