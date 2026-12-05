# TeamsTab.Delete.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamsTab.Delete.Group.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application | Application |  | Remove-MgTeamChannelTab, Remove-MgBetaTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
