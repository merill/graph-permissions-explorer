# TeamsTab.ReadWriteForTeam

> Allows a Teams app to read, install, upgrade, and uninstall all tabs to teams the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWriteForTeam.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Allow the Teams app to manage all tabs in teams
- Description: Allows a Teams app to read, install, upgrade, and uninstall all tabs to teams the signed-in user can access.
- ID: c975dd04-a06e-4fbb-9704-62daad77bb49
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Delegated |  | TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| POST | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Delegated |  | TeamsTab.Create (Delegated) | New-MgBetaTeamChannelTab, New-MgTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Delegated |  | TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| PATCH | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Delegated |  | TeamsTab.ReadWriteSelfForTeam (Delegated) | Update-MgTeamChannelTab, Update-MgBetaTeamChannelTab |
| DELETE | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Delegated |  | TeamsTab.ReadWriteSelfForTeam (Delegated) | Remove-MgTeamChannelTab, Remove-MgBetaTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
