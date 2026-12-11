# TeamTemplates.Read

> Allows the app to read the available Teams templates, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamTemplates.Read.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read available Teams templates
- Description: Allows the app to read the available Teams templates, on behalf of the signed-in user.
- ID: cd87405c-5792-4f15-92f7-debc0db6d1d6
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/teamTemplates` | beta | Delegated | Delegated |  | Get-MgBetaTeamworkTeamTemplate |
| GET | `/teamwork/teamTemplates?$expand=definitions` | beta | Delegated | Delegated |  | Get-MgBetaTeamworkTeamTemplate |
| GET | `/teamwork/teamTemplates/{id}/definitions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTeamworkTeamTemplateDefinition |
| GET | `/teamwork/teamTemplates/{id}/definitions/{id}/teamDefinition` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTemplate](https://learn.microsoft.com/graph/api/resources/teamstemplate?view=graph-rest-1.0)
- [teamTemplate](https://learn.microsoft.com/graph/api/resources/teamtemplate?view=graph-rest-1.0)
- [teamTemplateDefinition](https://learn.microsoft.com/graph/api/resources/teamtemplatedefinition?view=graph-rest-1.0)
