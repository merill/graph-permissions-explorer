# TeamsTab.ReadWriteForTeam.All

> Allows a Teams app to read, install, upgrade, and uninstall all tabs in any team, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWriteForTeam.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Allow the Teams app to manage all tabs for all teams
- Description: Allows a Teams app to read, install, upgrade, and uninstall all tabs in any team, without a signed-in user.
- ID: 6163d4f4-fbf8-43da-a7b4-060fe85ed148
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application |  | TeamsTab.Read.Group (Application) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| POST | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application |  | TeamsTab.Create.Group (Application) | New-MgBetaTeamChannelTab, New-MgTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application |  | TeamsTab.Read.Group (Application) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| PATCH | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application |  | TeamsTab.ReadWrite.Group (Application) | Update-MgTeamChannelTab, Update-MgBetaTeamChannelTab |
| DELETE | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application |  | TeamsTab.Delete.Group (Application) | Remove-MgTeamChannelTab, Remove-MgBetaTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
