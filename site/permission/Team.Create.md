# Team.Create

> Allows the app to create teams on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Team.Create.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Create teams
- Description: Allows the app to create teams without a signed-in user. 
- ID: 23fc2474-f741-46ce-8465-674744c5c361
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Create teams
- Description: Allows the app to create teams on behalf of the signed-in user.
- ID: 7825d5d6-6049-4ce7-bdf6-3b8d53f4bcd0
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teams` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeam, New-MgBetaTeam |
| POST | `/teams/{id}/clone` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgTeam, Copy-MgBetaTeam |

## Data it exposes

- [clonableteamparts](https://learn.microsoft.com/graph/api/resources/clonableteamparts?view=graph-rest-1.0)
- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [directorySettingTemplate](https://learn.microsoft.com/graph/api/resources/directorysettingtemplate?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [teamvisibilitytype](https://learn.microsoft.com/graph/api/resources/teamvisibilitytype?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
