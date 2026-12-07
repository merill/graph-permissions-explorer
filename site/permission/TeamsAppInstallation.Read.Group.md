# TeamsAppInstallation.Read.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.Read.Group.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) |  |
| GET | `/teams/{id}/channels/{id}/enabledApps` | v1.0, beta | Application | Application |  | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/channels/{id}/enabledApps/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application | Application |  | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/permissionGrants` | v1.0, beta | Application | Application |  | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
