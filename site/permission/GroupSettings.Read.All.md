# GroupSettings.Read.All

> Allows the app to read a list of tenant-level or group-specific group settings objects, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/GroupSettings.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all group settings
- Description: Allows the app to read a list of tenant-level or group-specific group settings objects, without a signed-in user.
- ID: f3c4f514-c65a-43f5-bfce-1735872258dd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all group settings that user can access
- Description: Allows the app to read a list of tenant-level or group-specific group settings objects, on behalf of the signed-in user.
- ID: 2eb2bc92-94ef-4c6b-b4ab-2a09bc975e0e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directorySettingTemplates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectorySettingTemplate |
| GET | `/directorySettingTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectorySettingTemplate |
| GET | `/groups/{id}/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupSetting, Get-MgBetaGroupSetting |
| GET | `/groupSettings` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/groupSettings/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/groupSettingTemplates` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgGroupSettingTemplateGroupSettingTemplate |
| GET | `/groupSettingTemplates/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgGroupSettingTemplateGroupSettingTemplate |
| GET | `/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectorySetting |
| GET | `/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectorySetting |

## Data it exposes

- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [directorySettingTemplate](https://learn.microsoft.com/graph/api/resources/directorysettingtemplate?view=graph-rest-1.0)
- [groupSetting](https://learn.microsoft.com/graph/api/resources/groupsetting?view=graph-rest-1.0)
- [groupSettingTemplate](https://learn.microsoft.com/graph/api/resources/groupsettingtemplate?view=graph-rest-1.0)
