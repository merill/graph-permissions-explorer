# UserWindowsSettings.ReadWrite.All

> Allows the app to read and write a user's windows settings which are stored in cloud and their values on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/UserWindowsSettings.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and write windows settings for all devices
- Description: Allows the app to read and write a user's windows settings which are stored in cloud and their values on behalf of the signed-in user.
- ID: dcb1026d-b7e1-4d31-9f61-6724d5140bf9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}@{id}/settings/windows` | beta | Delegated |  | UserWindowsSettings.Read.All (Delegated) |  |
| DELETE | `/users/{id}@{id}/settings/windows` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/settings/windows` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWindows, Get-MgBetaUserSettingWindows |
| DELETE | `/users/{id}/settings/windows` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [windowsSetting](https://learn.microsoft.com/graph/api/resources/windowssetting?view=graph-rest-1.0)
