# TeamTemplates.Read.All

> Allows the app to read all available Teams Templates, without a signed-user.

Source: https://graphpermissions.merill.net/permission/TeamTemplates.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all available Teams Templates
- Description: Allows the app to read all available Teams Templates, without a signed-user.
- ID: 6323133e-1f6e-46d4-9372-ac33a0870636
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/teamTemplates` | beta | Application | Application |  | Get-MgBetaTeamworkTeamTemplate |
| GET | `/teamwork/teamTemplates?$expand=definitions` | beta | Application | Application |  | Get-MgBetaTeamworkTeamTemplate |
| GET | `/teamwork/teamTemplates/{id}/definitions/{id}` | beta | Application | Application |  | Get-MgBetaTeamworkTeamTemplateDefinition |
| GET | `/teamwork/teamTemplates/{id}/definitions/{id}/teamDefinition` | beta | Application | Application |  |  |

## Data it exposes

- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTemplate](https://learn.microsoft.com/graph/api/resources/teamstemplate?view=graph-rest-1.0)
- [teamTemplate](https://learn.microsoft.com/graph/api/resources/teamtemplate?view=graph-rest-1.0)
- [teamTemplateDefinition](https://learn.microsoft.com/graph/api/resources/teamtemplatedefinition?view=graph-rest-1.0)
