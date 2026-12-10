# TeamsAppInstallation.ManageSelectedForTeam.All

> Allows the app to read, install, upgrade, and uninstall selected Teams apps in any team, without a signed-in user. Gives the ability to manage permission grants for accessing those specific teams' data.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ManageSelectedForTeam.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Manage installation and permission grants of selected Teams apps in all teams
- Description: Allows the app to read, install, upgrade, and uninstall selected Teams apps in any team, without a signed-in user. Gives the ability to manage permission grants for accessing those specific teams' data.
- ID: b448d252-1f26-4227-b6ff-21ab510975a2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/installations` | v1.0, beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/enabledApps` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/channels/{id}/enabledApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| DELETE | `/teams/{id}/channels/{id}/enabledApps/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| POST | `/teams/{id}/channels/{id}/enabledApps/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps` | beta | Application |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application) | New-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| DELETE | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application) | Remove-MgTeamInstalledApp, Remove-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForTeam.All (Application) | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/permissiongrants` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
