# TeamworkTag.ReadWrite

> Allows the app to read and write tags in Teams, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkTag.ReadWrite.html
Last changed: 2026-12-17 (2 APIs added)
Data checked: 2026-12-26

## Permission types


### Delegated

- Display name: Read and write tags in Teams
- Description: Allows the app to read and write tags in Teams, on behalf of the signed-in user.
- ID: 539dabd7-b5b6-4117-b164-d60cd15a8671
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/tags` | beta | Delegated |  | TeamworkTag.Read (Delegated) |  |
| POST | `/teams/{id}/channels/{id}/tags` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}` | beta | Delegated |  | TeamworkTag.Read (Delegated) |  |
| PATCH | `/teams/{id}/channels/{id}/tags/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/teams/{id}/channels/{id}/tags/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members` | beta | Delegated |  | TeamworkTag.Read (Delegated) |  |
| POST | `/teams/{id}/channels/{id}/tags/{id}/members` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/tags/{id}/members/{id}` | beta | Delegated |  | TeamworkTag.Read (Delegated) |  |
| DELETE | `/teams/{id}/channels/{id}/tags/{id}/members/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/tags` | v1.0, beta | Delegated |  | TeamworkTag.Read (Delegated) | Get-MgTeamTag, Get-MgBetaTeamTag |
| POST | `/teams/{id}/tags` | v1.0, beta | Delegated | Delegated |  | New-MgTeamTag, New-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}` | v1.0, beta | Delegated |  | TeamworkTag.Read (Delegated) | Get-MgTeamTag, Get-MgBetaTeamTag |
| PATCH | `/teams/{id}/tags/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgTeamTag, Update-MgBetaTeamTag |
| DELETE | `/teams/{id}/tags/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgTeamTag, Remove-MgBetaTeamTag |
| GET | `/teams/{id}/tags/{id}/members` | v1.0, beta | Delegated |  | TeamworkTag.Read (Delegated) | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |
| POST | `/teams/{id}/tags/{id}/members` | v1.0, beta | Delegated | Delegated |  | New-MgTeamTagMember, New-MgBetaTeamTagMember |
| GET | `/teams/{id}/tags/{id}/members/{id}` | v1.0, beta | Delegated |  | TeamworkTag.Read (Delegated) | Get-MgTeamTagMember, Get-MgBetaTeamTagMember |
| DELETE | `/teams/{id}/tags/{id}/members/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgTeamTagMember, Remove-MgBetaTeamTagMember |

## Data it exposes

- [teamworkChannelTag](https://learn.microsoft.com/graph/api/resources/teamworkchanneltag?view=graph-rest-1.0)
- [teamworkTag](https://learn.microsoft.com/graph/api/resources/teamworktag?view=graph-rest-1.0)
- [teamworkTagMember](https://learn.microsoft.com/graph/api/resources/teamworktagmember?view=graph-rest-1.0)
