# UserShiftPreferences.ReadWrite.All

> Allows the app to manage all users' shift schedule preferences without a signed-in user.

Source: https://graphpermissions.merill.net/permission/UserShiftPreferences.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all user shift preferences
- Description: Allows the app to manage all users' shift schedule preferences without a signed-in user.
- ID: d1eec298-80f3-49b0-9efb-d90e224798ac
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/settings/shiftPreferences` | v1.0, beta | Application | Application |  | Get-MgUserSettingShiftPreference, Get-MgBetaUserSettingShiftPreference |
| PATCH | `/users/{id}/settings/shiftPreferences` | v1.0 | Application | Application |  | Update-MgUserSettingShiftPreference |

## Data it exposes

- [shiftPreferences](https://learn.microsoft.com/graph/api/resources/shiftpreferences?view=graph-rest-1.0)
