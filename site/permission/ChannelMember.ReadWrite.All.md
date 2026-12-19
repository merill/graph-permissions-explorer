# ChannelMember.ReadWrite.All

> Add and remove members from channels, on behalf of the signed-in user. Also allows changing a member's role, for example from owner to non-owner.

Source: https://graphpermissions.merill.net/permission/ChannelMember.ReadWrite.All.html
Data checked: 2026-12-19

## Permission types

### Application

- Display name: Add and remove members from all channels
- Description: Add and remove members from all channels, without a signed-in user. Also allows changing a member's role, for example from owner to non-owner.
- ID: 35930dcf-aceb-4bd1-b99a-8ffed403c974
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Add and remove members from channels
- Description: Add and remove members from channels, on behalf of the signed-in user. Also allows changing a member's role, for example from owner to non-owner.
- ID: 0c3e411a-ce45-4cd1-8f30-f99a3efa7b11
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (22)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/members/{id}` | v1.0 | Application |  | ChatMember.Read.All (Application) | Get-MgChatMember |
| GET | `/teams/{id}/channels/{id}/allMembers` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) | Get-MgTeamChannelMember, Get-MgBetaTeamChannelMember |
| GET | `/teams/{id}/channels/{id}/allMembers/{id}` | beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) | Get-MgBetaTeamChannelMember |
| GET | `/teams/{id}/channels/{id}/doesuserhaveaccess` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) |  |
| GET | `/teams/{id}/channels/{id}/doesUserHaveAccess(userId='@userId',tenantId='@tenantId',userPrincipalName='@userPrincipalName')` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.All (Application) | Invoke-MgHaveTeamChannel, Invoke-MgBetaHaveTeamChannel |
| GET | `/teams/{id}/channels/{id}/joinedUsers` | beta | Application, Delegated |  | ChannelMember.Read.All (Application) | Get-MgBetaTeamChannelJoinedUser |
| POST | `/teams/{id}/channels/{id}/joinedUsers` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaTeamChannelJoinedUser |
| GET | `/teams/{id}/channels/{id}/joinedUsers/{id}` | beta | Application, Delegated |  | ChannelMember.Read.All (Application) | Get-MgBetaTeamChannelJoinedUser |
| POST | `/teams/{id}/channels/{id}/joinedUsers/add` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaTeamChannelJoinedUser |
| GET | `/teams/{id}/channels/{id}/joinRequests` | beta | Delegated |  | ChannelMember.Read.All (Delegated) |  |
| GET | `/teams/{id}/channels/{id}/joinRequests/{id}` | beta | Delegated |  | ChannelMember.Read.All (Delegated) |  |
| POST | `/teams/{id}/channels/{id}/joinRequests/approve` | beta | Delegated | Delegated |  |  |
| POST | `/teams/{id}/channels/{id}/joinRequests/reject` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/members` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) |  |
| POST | `/teams/{id}/channels/{id}/members` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.ReadWrite.Group (Application) |  |
| GET | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) |  |
| PATCH | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.ReadWrite.Group (Application) |  |
| DELETE | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.ReadWrite.Group (Application) |  |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) | Get-MgTeamChannelSharedWithTeam, Get-MgBetaTeamChannelSharedWithTeam |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams/{id}` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) | Get-MgTeamChannelSharedWithTeam, Get-MgBetaTeamChannelSharedWithTeam |
| DELETE | `/teams/{id}/channels/{id}/sharedWithTeams/{id}` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.ReadWrite.Group (Application) | Remove-MgTeamChannelSharedWithTeam, Remove-MgBetaTeamChannelSharedWithTeam |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams/{id}/allowedMembers` | v1.0, beta | Application, Delegated |  | ChannelMember.Read.Group (Application), ChannelMember.Read.All (Delegated) | Get-MgTeamChannelSharedWithTeamAllowedMember, Get-MgBetaTeamChannelSharedWithTeamAllowedMember |

## Data it exposes

- [aadUserConversationMember](https://learn.microsoft.com/graph/api/resources/aaduserconversationmember?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelJoinRequest](https://learn.microsoft.com/graph/api/resources/channeljoinrequest?view=graph-rest-1.0)
- [channelJoinRequestActionResult](https://learn.microsoft.com/graph/api/resources/channeljoinrequestactionresult?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [sharedWithChannelTeamInfo](https://learn.microsoft.com/graph/api/resources/sharedwithchannelteaminfo?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userIdentity](https://learn.microsoft.com/graph/api/resources/useridentity?view=graph-rest-1.0)
