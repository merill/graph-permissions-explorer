# TeamsAppInstallation.ReadWriteAndConsentForTeam

> Allows the app to read, install, upgrade, and uninstall Teams apps in teams the signed-in user can access. Gives the ability to manage permission grants for accessing those specific teams' data.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteAndConsentForTeam.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Manage installed Teams apps in teams
- Description: Allows the app to read, install, upgrade, and uninstall Teams apps in teams the signed-in user can access. Gives the ability to manage permission grants for accessing those specific teams' data.
- ID: 946349d5-2a9d-4535-abc0-7beeacaedd1d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |

## Data it exposes

- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
