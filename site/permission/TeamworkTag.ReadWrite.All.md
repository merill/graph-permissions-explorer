# TeamworkTag.ReadWrite.All

> Allows the app to read and write tags in Teams without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkTag.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write tags in Teams
- Description: Allows the app to read and write tags in Teams without a signed-in user.
- ID: a3371ca5-911d-46d6-901c-42c8c7a937d8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tags` | beta | Application |  | TeamworkTag.Read.All (Application) |  |
| POST | `/teams/{id}/channels/{id}/tags` | beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}` | beta | Application |  | TeamworkTag.Read.All (Application) |  |
| PATCH | `/teams/{id}/channels/{id}/tags/{id}` | beta | Application | Application |  |  |
| DELETE | `/teams/{id}/channels/{id}/tags/{id}` | beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members` | beta | Application |  | TeamworkTag.Read.All (Application) |  |
| POST | `/teams/{id}/channels/{id}/tags/{id}/members` | beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members/{id}` | beta | Application |  | TeamworkTag.Read.All (Application) |  |
| DELETE | `/teams/{id}/channels/{id}/tags/{id}/members/{id}` | beta | Application | Application |  |  |
| GET | `/teams/{id}/tags` | v1.0, beta | Application |  | TeamworkTag.Read.All (Application) | Get-MgTeamTag, Get-MgBetaTeamTag |
| POST | `/teams/{id}/tags` | v1.0, beta | Application | Application |  | New-MgTeamTag, New-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}` | v1.0, beta | Application |  | TeamworkTag.Read.All (Application) | Get-MgTeamTag, Get-MgBetaTeamTag |
| PATCH | `/teams/{id}/tags/{id}` | v1.0, beta | Application | Application |  | Update-MgTeamTag, Update-MgBetaTeamTag |
| DELETE | `/teams/{id}/tags/{id}` | v1.0, beta | Application | Application |  | Remove-MgTeamTag, Remove-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}/members` | v1.0, beta | Application |  | TeamworkTag.Read.All (Application) | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |
| POST | `/teams/{id}/tags/{id}/members` | v1.0, beta | Application | Application |  | New-MgTeamTagMember, New-MgBetaTeamTagMember |
| GET | `/teams/{id}/tags/{id}/members/{id}` | v1.0, beta | Application |  | TeamworkTag.Read.All (Application) | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |
| DELETE | `/teams/{id}/tags/{id}/members/{id}` | v1.0, beta | Application | Application |  | Remove-MgTeamTagMember, Remove-MgBetaTeamTagMember |

## Data it exposes

- [teamworkChannelTag](https://learn.microsoft.com/graph/api/resources/teamworkchanneltag?view=graph-rest-1.0)
- [teamworkTag](https://learn.microsoft.com/graph/api/resources/teamworktag?view=graph-rest-1.0)
- [teamworkTagMember](https://learn.microsoft.com/graph/api/resources/teamworktagmember?view=graph-rest-1.0)
