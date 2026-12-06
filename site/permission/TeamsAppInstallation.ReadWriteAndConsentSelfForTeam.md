# TeamsAppInstallation.ReadWriteAndConsentSelfForTeam

> Allows a Teams app to read, install, upgrade, and uninstall itself in teams the signed-in user can access, and manage its permission grants for accessing those specific teams' data.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteAndConsentSelfForTeam.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Allow the Teams app to manage itself and its permission grants in teams
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself in teams the signed-in user can access, and manage its permission grants for accessing those specific teams' data.
- ID: 4a6bbf29-a0e1-4a4d-a7d1-cef17f772975
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | New-MgTeamInstalledApp, New-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |
| POST | `/teams/87654321-0abc-zqf0-321456789q/installedapps` | beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) |  |

## Data it exposes

- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
