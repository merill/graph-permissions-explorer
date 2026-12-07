# TeamSettings.ReadWrite.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamSettings.ReadWrite.Group.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}` | v1.0, beta | Application | Application |  | Get-MgTeam, Get-MgBetaTeam |
| PATCH | `/teams/{id}` | v1.0, beta | Application | Application |  | Update-MgTeam, Update-MgBetaTeam |
| POST | `/teams/{id}/archive` | v1.0, beta | Application | Application |  | Invoke-MgArchiveTeam, Invoke-MgBetaArchiveTeam |
| POST | `/teams/{id}/unarchive` | v1.0, beta | Application | Application |  | Invoke-MgUnarchiveTeam, Invoke-MgBetaUnarchiveTeam |

## Data it exposes

- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
