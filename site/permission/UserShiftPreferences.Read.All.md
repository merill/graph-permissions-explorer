# UserShiftPreferences.Read.All

> Allows the app to read all users' shift schedule preferences without a signed-in user.

Source: https://graphpermissions.merill.net/permission/UserShiftPreferences.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all user shift preferences
- Description: Allows the app to read all users' shift schedule preferences without a signed-in user.
- ID: de023814-96df-4f53-9376-1e2891ef5a18
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/settings/shiftPreferences` | v1.0, beta | Application | Application |  | Get-MgUserSettingShiftPreference, Get-MgBetaUserSettingShiftPreference |

## Data it exposes

- [shiftPreferences](https://learn.microsoft.com/graph/api/resources/shiftpreferences?view=graph-rest-1.0)
