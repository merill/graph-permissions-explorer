# TeamSettings.Read.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamSettings.Read.Group.html
Data checked: 2026-12-07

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
| GET | `/teams/{id}` | v1.0, beta | Application | Application |  | Get-MgTeam, Get-MgBetaTeam |

## Data it exposes

- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
