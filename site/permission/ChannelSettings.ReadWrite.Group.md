# ChannelSettings.ReadWrite.Group

> 

Source: https://graphpermissions.merill.net/permission/ChannelSettings.ReadWrite.Group.html
Data checked: 2026-12-08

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
| GET | `/teams/{id}/channels` | v1.0, beta | Application |  | ChannelSettings.Read.Group (Application) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| PATCH | `/teams/{id}/channels/{id}` | v1.0, beta | Application | Application |  | Update-MgTeamChannel, Update-MgBetaTeamChannel |
| GET | `/teams/{id}/primaryChannel` | v1.0, beta | Application |  | ChannelSettings.Read.Group (Application) | Get-MgTeamPrimaryChannel, Get-MgBetaTeamPrimaryChannel |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelModerationSettings](https://learn.microsoft.com/graph/api/resources/channelmoderationsettings?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
