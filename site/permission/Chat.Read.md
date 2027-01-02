# Chat.Read

> Allows an app to read 1 on 1 or group chats threads, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Chat.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2027-01-02

## Permission types


### Delegated

- Display name: Read user chat messages
- Description: Allows an app to read 1 on 1 or group chats threads, on behalf of the signed-in user.
- ID: f501c180-9344-439a-bca0-6cbf209fd270
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (44)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChat, Get-MgBetaChat |
| GET | `/chats/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChat, Get-MgBetaChat |
| GET | `/chats/{id}/members` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChatMember, Get-MgBetaChatMember |
| GET | `/chats/{id}/members/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChatMember, Get-MgBetaChatMember |
| GET | `/chats/{id}/messages` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessage, Get-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessage, Get-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}/$value` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/chats/{id}/operations` | beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgBetaChatOperation |
| GET | `/chats/{id}/operations/{id}` | beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgBetaChatOperation |
| GET | `/chats/{id}/pinnedMessages` | v1.0, beta | Delegated | Delegated |  | Get-MgChatPinnedMessage, Get-MgBetaChatPinnedMessage |
| GET | `/me/chats` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/me/chats/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/me/chats/{id}/messages` | v1.0, beta | Delegated | Delegated |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/me/chats/{id}/messages/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| POST | `/search/query` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Invoke-MgQuerySearch, Invoke-MgBetaQuerySearch |
| GET | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/teams/{id}/channels/{id}/members/{id}` | v1.0 | Delegated |  |  |  |
| GET | `/teams/{id}/channels/{id}/messages/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelMessage, Get-MgBetaTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies` | beta | Delegated | Delegated |  | Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelMessageReply, Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/users/{id}/chats` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/users/{id}/chats/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/users/{id}/chats/{id}/members` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChatMember, Get-MgBetaUserChatMember |
| GET | `/users/{id}/chats/{id}/members/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChatMember, Get-MgBetaUserChatMember |
| GET | `/users/{id}/chats/{id}/messages` | v1.0, beta | Delegated | Delegated |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Delegated | Delegated |  | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |

## Data it exposes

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
- [chatMessageHostedContent](https://learn.microsoft.com/graph/api/resources/chatmessagehostedcontent?view=graph-rest-1.0)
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
- [search-api-overview](https://learn.microsoft.com/graph/api/resources/search-api-overview?view=graph-rest-1.0)
- [searchHit](https://learn.microsoft.com/graph/api/resources/searchhit?view=graph-rest-1.0)
- [searchRequest](https://learn.microsoft.com/graph/api/resources/searchrequest?view=graph-rest-1.0)
- [searchResponse](https://learn.microsoft.com/graph/api/resources/searchresponse?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
