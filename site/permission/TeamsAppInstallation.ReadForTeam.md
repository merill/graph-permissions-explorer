# TeamsAppInstallation.ReadForTeam

> Allows the app to read the Teams apps that are installed in teams the signed-in user can access. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadForTeam.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read installed Teams apps in teams
- Description: Allows the app to read the Teams apps that are installed in teams the signed-in user can access. Does not give the ability to read application-specific settings.
- ID: 5248dcb1-f83b-4ec3-9f4d-a4428a961a72
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/enabledApps` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/channels/{id}/enabledApps/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForTeam (Delegated) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/permissionGrants` | v1.0, beta | Delegated |  |  | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
