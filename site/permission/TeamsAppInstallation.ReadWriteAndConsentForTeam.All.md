# TeamsAppInstallation.ReadWriteAndConsentForTeam.All

> Allows the app to read, install, upgrade, and uninstall Teams apps in any team, without a signed-in user. Gives the ability to manage permission grants for accessing those specific teams' data.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteAndConsentForTeam.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Manage installation and permission grants of Teams apps for all teams
- Description: Allows the app to read, install, upgrade, and uninstall Teams apps in any team, without a signed-in user. Gives the ability to manage permission grants for accessing those specific teams' data.
- ID: b0c13be0-8e20-4bc5-8c55-963c23a39ce9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) |  |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application) | New-MgTeamInstalledApp, New-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application) | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |
| POST | `/teams/87654321-0abc-zqf0-321456789q/installedapps` | beta | Application |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application) |  |

## Data it exposes

- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
