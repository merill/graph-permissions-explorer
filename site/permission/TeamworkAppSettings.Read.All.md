# TeamworkAppSettings.Read.All

> Allows the app to read the Teams app settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkAppSettings.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read Teams app settings
- Description: Allows the app to read the Teams app settings without a signed-in user.
- ID: 475ebe88-f071-4bd7-af2b-642952bd4986
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Teams app settings
- Description: Allows the app to read the Teams app settings on behalf of the signed-in user.
- ID: 44e060c4-bbdc-4256-a0b9-dcc0396db368
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/teamsAppSettings` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamworkTeamAppSetting, Get-MgBetaTeamworkTeamAppSetting |

## Data it exposes

- [teamsAppSettings](https://learn.microsoft.com/graph/api/resources/teamsappsettings?view=graph-rest-1.0)
