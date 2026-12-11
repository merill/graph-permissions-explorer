# UserWindowsSettings.Read.All

> Allows the app to read a user's windows settings which are stored in cloud and their values on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/UserWindowsSettings.Read.All.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read windows settings for all devices
- Description: Allows the app to read a user's windows settings which are stored in cloud and their values on behalf of the signed-in user.
- ID: 77e07bab-1b34-40a5-bb6c-4b197b3f6027
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}@{id}/settings/windows` | beta | Delegated |  |  |  |
| GET | `/users/{id}@{id}/settings/windows/{id}` | beta | Delegated |  |  |  |
| GET | `/users/{id}@{id}/settings/windows/{id}/instances` | beta | Delegated |  |  |  |
| GET | `/users/{id}@{id}/settings/windows/{id}/instances/{id}` | beta | Delegated |  |  |  |
| GET | `/users/{id}/settings/windows` | v1.0, beta | Delegated |  |  | Get-MgUserSettingWindows, Get-MgBetaUserSettingWindows |
| GET | `/users/{id}/settings/windows/{id}` | v1.0, beta | Delegated |  |  | Get-MgUserSettingWindows, Get-MgBetaUserSettingWindows |
| GET | `/users/{id}/settings/windows/{id}/instances` | v1.0, beta | Delegated |  |  | Get-MgUserSettingWindowsInstance, Get-MgBetaUserSettingWindowsInstance |
| GET | `/users/{id}/settings/windows/{id}/instances/{id}` | v1.0, beta | Delegated |  |  | Get-MgUserSettingWindowsInstance, Get-MgBetaUserSettingWindowsInstance |

## Data it exposes

- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [windowsSetting](https://learn.microsoft.com/graph/api/resources/windowssetting?view=graph-rest-1.0)
- [windowsSettingInstance](https://learn.microsoft.com/graph/api/resources/windowssettinginstance?view=graph-rest-1.0)
