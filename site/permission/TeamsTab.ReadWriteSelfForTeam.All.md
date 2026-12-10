# TeamsTab.ReadWriteSelfForTeam.All

> Allows a Teams app to read, install, upgrade, and uninstall its own tabs in any team, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWriteSelfForTeam.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Allow the Teams app to manage only its own tabs for all teams
- Description: Allows a Teams app to read, install, upgrade, and uninstall its own tabs in any team, without a signed-in user.
- ID: 91c32b81-0ef0-453f-a5c7-4ce2e562f449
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
