# TeamworkTag.Read.All

> Allows the app to read tags in Teams without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkTag.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read tags in Teams
- Description: Allows the app to read tags in Teams without a signed-in user.
- ID: b74fd6c4-4bde-488e-9695-eeb100e4907f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tags` | beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}` | beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members` | beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members/{id}` | beta | Application | Application |  |  |
| GET | `/teams/{id}/tags` | v1.0, beta | Application | Application |  | Get-MgTeamTag, Get-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamTag, Get-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}/members` | v1.0, beta | Application | Application |  | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |
| GET | `/teams/{id}/tags/{id}/members/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |

## Data it exposes

- [teamworkChannelTag](https://learn.microsoft.com/graph/api/resources/teamworkchanneltag?view=graph-rest-1.0)
- [teamworkTag](https://learn.microsoft.com/graph/api/resources/teamworktag?view=graph-rest-1.0)
- [teamworkTagMember](https://learn.microsoft.com/graph/api/resources/teamworktagmember?view=graph-rest-1.0)
