# TeamsTab.ReadWriteSelfForTeam

> Allows a Teams app to read, install, upgrade, and uninstall its own tabs to teams the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWriteSelfForTeam.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Allow the Teams app to manage only its own tabs in teams
- Description: Allows a Teams app to read, install, upgrade, and uninstall its own tabs to teams the signed-in user can access.
- ID: f266662f-120a-4314-b26a-99b08617c7ef
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Delegated |  | TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| POST | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Delegated |  | TeamsTab.Create (Delegated) | New-MgBetaTeamChannelTab, New-MgTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| PATCH | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgTeamChannelTab, Update-MgBetaTeamChannelTab |
| DELETE | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgTeamChannelTab, Remove-MgBetaTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
