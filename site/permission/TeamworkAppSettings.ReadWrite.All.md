# TeamworkAppSettings.ReadWrite.All

> Allows the app to read and write the Teams app settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkAppSettings.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write Teams app settings
- Description: Allows the app to read and write the Teams app settings without a signed-in user.
- ID: ab5b445e-8f10-45f4-9c79-dd3f8062cc4e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Teams app settings
- Description: Allows the app to read and write the Teams app settings on behalf of the signed-in user.
- ID: 87c556f0-2bd9-4eed-bd74-5dd8af6eaf7e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/teamsAppSettings` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamworkTeamAppSetting, Get-MgBetaTeamworkTeamAppSetting |
| PATCH | `/teamwork/teamsAppSettings` | v1.0, beta | Delegated | Delegated |  | Update-MgTeamworkTeamAppSetting, Update-MgBetaTeamworkTeamAppSetting |

## Data it exposes

- [customAppSettings](https://learn.microsoft.com/graph/api/resources/customappsettings?view=graph-rest-1.0)
- [teamsAppSettings](https://learn.microsoft.com/graph/api/resources/teamsappsettings?view=graph-rest-1.0)
