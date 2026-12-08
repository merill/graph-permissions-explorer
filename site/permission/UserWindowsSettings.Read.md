# UserWindowsSettings.Read

> 

Source: https://graphpermissions.merill.net/permission/UserWindowsSettings.Read.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/settings/windows` | v1.0 | Delegated | Delegated |  | Get-MgUserSettingWindows |
| GET | `/me/settings/windows/{id}` | v1.0 | Delegated | Delegated |  | Get-MgUserSettingWindows |
| GET | `/me/settings/windows/{id}/instances` | v1.0 | Delegated | Delegated |  | Get-MgUserSettingWindowsInstance |
| GET | `/me/settings/windows/{id}/instances/{id}` | v1.0 | Delegated | Delegated |  | Get-MgUserSettingWindowsInstance |
| GET | `/users/{id}@{id}/settings/windows` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}@{id}/settings/windows/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}@{id}/settings/windows/{id}/instances` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}@{id}/settings/windows/{id}/instances/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/settings/windows` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWindows, Get-MgBetaUserSettingWindows |
| GET | `/users/{id}/settings/windows/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWindows, Get-MgBetaUserSettingWindows |
| GET | `/users/{id}/settings/windows/{id}/instances` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWindowsInstance, Get-MgBetaUserSettingWindowsInstance |
| GET | `/users/{id}/settings/windows/{id}/instances/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWindowsInstance, Get-MgBetaUserSettingWindowsInstance |

## Data it exposes

- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [windowsSetting](https://learn.microsoft.com/graph/api/resources/windowssetting?view=graph-rest-1.0)
- [windowsSettingInstance](https://learn.microsoft.com/graph/api/resources/windowssettinginstance?view=graph-rest-1.0)
