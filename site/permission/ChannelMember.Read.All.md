# ChannelMember.Read.All

> Read the members of channels, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ChannelMember.Read.All.html
Data checked: 2027-01-02

## Permission types

### Application

- Display name: Read the members of all channels
- Description: Read the members of all channels, without a signed-in user.
- ID: 3b55498e-47ec-484f-8136-9013221c06a9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read the members of channels
- Description: Read the members of channels, on behalf of the signed-in user.
- ID: 2eadaff8-0bce-4198-a6b9-2cfc35a30075
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/members/{id}` | v1.0 | Application, Delegated |  | ChatMember.Read.All (Application), Chat.ReadBasic (Delegated) | Get-MgChatMember |
| GET | `/subscriptions` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/teams/{id}/channels/{id}/allMembers` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) | Get-MgTeamChannelMember, Get-MgBetaTeamChannelMember |
| GET | `/teams/{id}/channels/{id}/allMembers/{id}` | beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) | Get-MgBetaTeamChannelMember |
| GET | `/teams/{id}/channels/{id}/doesuserhaveaccess` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) |  |
| GET | `/teams/{id}/channels/{id}/doesUserHaveAccess(userId='@userId',tenantId='@tenantId',userPrincipalName='@userPrincipalName')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgHaveTeamChannel, Invoke-MgBetaHaveTeamChannel |
| GET | `/teams/{id}/channels/{id}/joinedUsers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamChannelJoinedUser |
| GET | `/teams/{id}/channels/{id}/joinedUsers/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamChannelJoinedUser |
| GET | `/teams/{id}/channels/{id}/joinRequests` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/joinRequests/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/members` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) |  |
| GET | `/teams/{id}/channels/{id}/members/{id}` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) |  |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) | Get-MgTeamChannelSharedWithTeam, Get-MgBetaTeamChannelSharedWithTeam |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams/{id}` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) | Get-MgTeamChannelSharedWithTeam, Get-MgBetaTeamChannelSharedWithTeam |
| GET | `/teams/{id}/channels/{id}/sharedWithTeams/{id}/allowedMembers` | v1.0, beta | Application, Delegated | Delegated | ChannelMember.Read.Group (Application) | Get-MgTeamChannelSharedWithTeamAllowedMember, Get-MgBetaTeamChannelSharedWithTeamAllowedMember |

## Data it exposes

- [aadUserConversationMember](https://learn.microsoft.com/graph/api/resources/aaduserconversationmember?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelJoinRequest](https://learn.microsoft.com/graph/api/resources/channeljoinrequest?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [sharedWithChannelTeamInfo](https://learn.microsoft.com/graph/api/resources/sharedwithchannelteaminfo?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userIdentity](https://learn.microsoft.com/graph/api/resources/useridentity?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
