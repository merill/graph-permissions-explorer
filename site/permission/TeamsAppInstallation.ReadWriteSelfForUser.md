# TeamsAppInstallation.ReadWriteSelfForUser

> Allows a Teams app to read, install, upgrade, and uninstall itself for the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteSelfForUser.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Allow the Teams app to manage itself for a user
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself for the signed-in user.
- ID: 207e0cb1-3ce7-4922-b991-5a760c346ebc
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/teamwork/installedApps` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| POST | `/users/{id}/teamwork/installedApps` | v1.0, beta | Delegated | Delegated |  | New-MgUserTeamworkInstalledApp, New-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| DELETE | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTeamworkInstalledApp, Remove-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}/chat` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForUser (Delegated) | Get-MgUserTeamworkInstalledAppChat, Get-MgBetaUserTeamworkInstalledAppChat |
| POST | `/users/{id}/teamwork/installedApps/{id}/upgrade` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
