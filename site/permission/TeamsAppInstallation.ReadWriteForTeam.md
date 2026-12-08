# TeamsAppInstallation.ReadWriteForTeam

> Allows the app to read, install, upgrade, and uninstall Teams apps in teams the signed-in user can access. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteForTeam.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Manage installed Teams apps in teams
- Description: Allows the app to read, install, upgrade, and uninstall Teams apps in teams the signed-in user can access. Does not give the ability to read application-specific settings.
- ID: 2e25a044-2580-450d-8859-42eeb6e996c0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/enabledApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/channels/{id}/enabledApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| DELETE | `/teams/{id}/channels/{id}/enabledApps/{id}/$ref` | v1.0, beta | Delegated |  | TeamsAppInstallation.ManageSelectedForTeam (Delegated) |  |
| POST | `/teams/{id}/channels/{id}/enabledApps/$ref` | v1.0, beta | Delegated |  | TeamsAppInstallation.ManageSelectedForTeam (Delegated) |  |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | New-MgTeamInstalledApp, New-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| DELETE | `/teams/{id}/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Remove-MgTeamInstalledApp, Remove-MgBetaTeamInstalledApp |
| POST | `/teams/{id}/installedApps/{id}/upgrade` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Update-MgTeamInstalledApp, Update-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/permissionGrants` | v1.0, beta | Delegated |  |  | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |
| POST | `/teams/87654321-0abc-zqf0-321456789q/installedapps` | beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) |  |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
