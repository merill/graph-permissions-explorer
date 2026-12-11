# TeamsTab.ReadWrite.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWrite.Group.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application |  | TeamsTab.Read.Group (Application) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| PATCH | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application | Application |  | Update-MgTeamChannelTab, Update-MgBetaTeamChannelTab |
| DELETE | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application | Application |  | Remove-MgTeamChannelTab, Remove-MgBetaTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
