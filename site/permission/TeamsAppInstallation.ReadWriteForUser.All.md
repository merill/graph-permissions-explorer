# TeamsAppInstallation.ReadWriteForUser.All

> Allows the app to read, install, upgrade, and uninstall Teams apps for any user, without a signed-in user. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteForUser.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Manage Teams apps for all users
- Description: Allows the app to read, install, upgrade, and uninstall Teams apps for any user, without a signed-in user. Does not give the ability to read application-specific settings.
- ID: 74ef0291-ca83-4d02-8c7e-d2391e6a444f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) |  |
| GET | `/users/{id}/teamwork/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| POST | `/users/{id}/teamwork/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForUser.All (Application) | New-MgUserTeamworkInstalledApp, New-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| DELETE | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForUser.All (Application) | Remove-MgUserTeamworkInstalledApp, Remove-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}/chat` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledAppChat, Get-MgBetaUserTeamworkInstalledAppChat |
| POST | `/users/{id}/teamwork/installedApps/{id}/upgrade` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForUser.All (Application) |  |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
