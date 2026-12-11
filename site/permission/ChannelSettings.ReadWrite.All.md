# ChannelSettings.ReadWrite.All

> Read and write the names, descriptions, and settings of all channels, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ChannelSettings.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write the names, descriptions, and settings of all channels
- Description: Read and write the names, descriptions, and settings of all channels, without a signed-in user.
- ID: 243cded2-bd16-4fd6-a953-ff8177894c3d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write the names, descriptions, and settings of channels
- Description: Read and write the names, descriptions, and settings of all channels, on behalf of the signed-in user.
- ID: d649fb7c-72b4-4eec-b2b4-b15acf79e378
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/groups/{id}/team/channels/{id}/archive` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgArchiveGroupTeamChannel, Invoke-MgBetaArchiveGroupTeamChannel |
| POST | `/groups/{id}/team/channels/{id}/unarchive` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUnarchiveGroupTeamChannel, Invoke-MgBetaUnarchiveGroupTeamChannel |
| GET | `/teams/{id}/allChannels` | v1.0, beta | Application, Delegated |  | Channel.ReadBasic.All (Application) | Get-MgAllTeamChannel, Get-MgBetaAllTeamChannel |
| GET | `/teams/{id}/channels` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| GET | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated | Delegated | ChannelSettings.Read.Group (Application) | Get-MgTeamChannel, Get-MgBetaTeamChannel |
| PATCH | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated | Delegated | ChannelSettings.ReadWrite.Group (Application) | Update-MgTeamChannel, Update-MgBetaTeamChannel |
| POST | `/teams/{id}/channels/{id}/archive` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgArchiveTeamChannel, Invoke-MgBetaArchiveTeamChannel |
| POST | `/teams/{id}/channels/{id}/provisionEmail` | v1.0, beta | Delegated | Delegated |  | New-MgTeamChannelEmail, New-MgBetaTeamChannelEmail |
| POST | `/teams/{id}/channels/{id}/removeEmail` | v1.0, beta | Delegated | Delegated |  | Remove-MgTeamChannelEmail, Remove-MgBetaTeamChannelEmail |
| POST | `/teams/{id}/channels/{id}/unarchive` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUnarchiveTeamChannel, Invoke-MgBetaUnarchiveTeamChannel |
| GET | `/teams/{id}/incomingChannels` | v1.0, beta | Application, Delegated |  | Channel.ReadBasic.All (Application) | Get-MgTeamIncomingChannel, Get-MgBetaTeamIncomingChannel |
| GET | `/teams/{id}/primaryChannel` | v1.0, beta | Application, Delegated |  | ChannelSettings.Read.Group (Application), Channel.ReadBasic.All (Delegated) | Get-MgTeamPrimaryChannel, Get-MgBetaTeamPrimaryChannel |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelModerationSettings](https://learn.microsoft.com/graph/api/resources/channelmoderationsettings?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
