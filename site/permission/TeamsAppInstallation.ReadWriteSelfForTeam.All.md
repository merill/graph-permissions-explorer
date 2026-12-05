# TeamsAppInstallation.ReadWriteSelfForTeam.All

> Allows a Teams app to read, install, upgrade, and uninstall itself in any team, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteSelfForTeam.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Allow the Teams app to manage itself for all teams
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself in any team, without a signed-in user.
- ID: 9f67436c-5415-4e7f-8ac1-3014a7132630
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application | Application |  | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps` | v1.0, beta | Application | Application |  | New-MgTeamInstalledApp, New-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| DELETE | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application | Application |  | Remove-MgTeamInstalledApp, Remove-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Application | Application |  | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/permissionGrants` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |
| POST | `/teams/87654321-0abc-zqf0-321456789q/installedapps` | beta | Application | Application |  |  |

## Data it exposes

- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
