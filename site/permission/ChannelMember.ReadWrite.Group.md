# ChannelMember.ReadWrite.Group

> 

Source: https://graphpermissions.merill.net/permission/ChannelMember.ReadWrite.Group.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/allMembers` | v1.0, beta | Application |  | ChannelMember.Read.Group (Application) | Get-MgTeamChannelMember, Get-MgBetaTeamChannelMember |
| GET | `/teams/{id}/channels/{id}/allMembers/{id}` | beta | Application |  | ChannelMember.Read.Group (Application) | Get-MgBetaTeamChannelMember |
| GET | `/teams/{id}/channels/{id}/doesuserhaveaccess` | v1.0, beta | Application |  | ChannelMember.Read.Group (Application) |  |
| GET | `/teams/{id}/channels/{id}/members` | v1.0, beta | Application |  | ChannelMember.Read.Group (Application) |  |
| POST | `/teams/{id}/channels/{id}/members` | v1.0, beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application |  | ChannelMember.Read.Group (Application) |  |
| PATCH | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams` | v1.0, beta | Application |  | ChannelMember.Read.Group (Application) | Get-MgTeamChannelSharedWithTeam, Get-MgBetaTeamChannelSharedWithTeam |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams/{id}` | v1.0, beta | Application |  | ChannelMember.Read.Group (Application) | Get-MgTeamChannelSharedWithTeam, Get-MgBetaTeamChannelSharedWithTeam |
| DELETE | `/teams/{id}/channels/{id}/sharedWithTeams/{id}` | v1.0, beta | Application | Application |  | Remove-MgTeamChannelSharedWithTeam, Remove-MgBetaTeamChannelSharedWithTeam |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams/{id}/allowedMembers` | v1.0, beta | Application |  | ChannelMember.Read.Group (Application) | Get-MgTeamChannelSharedWithTeamAllowedMember, Get-MgBetaTeamChannelSharedWithTeamAllowedMember |

## Data it exposes

- [aadUserConversationMember](https://learn.microsoft.com/graph/api/resources/aaduserconversationmember?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [sharedWithChannelTeamInfo](https://learn.microsoft.com/graph/api/resources/sharedwithchannelteaminfo?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
