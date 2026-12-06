# TeamworkTag.Read

> Allows the app to read tags in Teams, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkTag.Read.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read tags in Teams
- Description: Allows the app to read tags in Teams, on behalf of the signed-in user.
- ID: 57587d0b-8399-45be-b207-8050cec54575
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tags` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/tags` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamTag, Get-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamTag, Get-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}/members` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |
| GET | `/teams/{id}/tags/{id}/members/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |

## Data it exposes

- [teamworkChannelTag](https://learn.microsoft.com/graph/api/resources/teamworkchanneltag?view=graph-rest-1.0)
- [teamworkTag](https://learn.microsoft.com/graph/api/resources/teamworktag?view=graph-rest-1.0)
- [teamworkTagMember](https://learn.microsoft.com/graph/api/resources/teamworktagmember?view=graph-rest-1.0)
