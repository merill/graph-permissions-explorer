# TeamMember.ReadWrite.All

> Add and remove members from teams, on behalf of the signed-in user. Also allows changing a member's role, for example from owner to non-owner.

Source: https://graphpermissions.merill.net/permission/TeamMember.ReadWrite.All.html
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Add and remove members from all teams
- Description: Add and remove members from all teams, without a signed-in user. Also allows changing a team member's role, for example from owner to non-owner.
- ID: 0121dc95-1b9f-4aed-8bac-58c5ac466691
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Add and remove members from teams
- Description: Add and remove members from teams, on behalf of the signed-in user. Also allows changing a member's role, for example from owner to non-owner.
- ID: 4a06efd2-f825-4e34-813e-82a57b03d1ee
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (19)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/subscriptions` | beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgBetaSubscription |
| POST | `/subscriptions` | beta | Application |  | ChatMember.Read.Chat (Application) | New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | beta | Application |  | ChatMember.Read.Chat (Application) | Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | beta | Application |  | ChatMember.Read.Chat (Application) | Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgBetaSubscriptionVapidPublicKey |
| PATCH | `/teams/{id}/channels/{id}/members/{id}` | beta | Application, Delegated |  | ChannelMember.ReadWrite.Group (Application), ChannelMember.ReadWrite.All (Delegated) |  |
| GET | `/teams/{id}/joinRequests` | beta | Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Delegated) |  |
| GET | `/teams/{id}/joinRequests/{id}` | beta | Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Delegated) |  |
| POST | `/teams/{id}/joinRequests/approve` | beta | Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Delegated) |  |
| POST | `/teams/{id}/joinRequests/reject` | beta | Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Delegated) |  |
| GET | `/teams/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamMember, Get-MgBetaTeamMember |
| POST | `/teams/{id}/members` | v1.0, beta | Application, Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Application) | New-MgTeamMember, New-MgBetaTeamMember |
| GET | `/teams/{id}/members/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamMember, Get-MgBetaTeamMember |
| PATCH | `/teams/{id}/members/{id}` | v1.0, beta | Application, Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Application) | Update-MgBetaTeamMember, Update-MgTeamMember |
| DELETE | `/teams/{id}/members/{id}` | v1.0, beta | Application, Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Application) | Remove-MgTeamMember, Remove-MgBetaTeamMember |
| POST | `/teams/{id}/members/add` | v1.0, beta | Application, Delegated |  | TeamMember.ReadWriteNonOwnerRole.All (Application) | Add-MgTeamMember, Add-MgBetaTeamMember |
| POST | `/teams/{id}/members/remove` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [aadUserConversationMember](https://learn.microsoft.com/graph/api/resources/aaduserconversationmember?view=graph-rest-1.0)
- [actionResultPart](https://learn.microsoft.com/graph/api/resources/actionresultpart?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [change-notifications-api-overview](https://learn.microsoft.com/graph/api/resources/change-notifications-api-overview?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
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
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamJoinRequest](https://learn.microsoft.com/graph/api/resources/teamjoinrequest?view=graph-rest-1.0)
- [teamJoinRequestActionResult](https://learn.microsoft.com/graph/api/resources/teamjoinrequestactionresult?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
