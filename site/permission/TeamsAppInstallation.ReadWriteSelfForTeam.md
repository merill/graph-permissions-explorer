# TeamsAppInstallation.ReadWriteSelfForTeam

> Allows a Teams app to read, install, upgrade, and uninstall itself to teams the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteSelfForTeam.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Allow the app to manage itself in teams
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself to teams the signed-in user can access.
- ID: 0f4595f7-64b1-4e13-81bc-11a249df07a9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/installedApps` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps` | v1.0, beta | Delegated | Delegated |  | New-MgTeamInstalledApp, New-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application, Delegated | Delegated | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| DELETE | `/teams/{id}/installedApps/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgTeamInstalledApp, Remove-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Delegated | Delegated |  | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/permissionGrants` | v1.0, beta | Delegated |  |  | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |
| POST | `/teams/87654321-0abc-zqf0-321456789q/installedapps` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
