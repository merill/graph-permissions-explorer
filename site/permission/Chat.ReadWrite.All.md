# Chat.ReadWrite.All

> Allows an app to read and write all one-to-one and group chats in Microsoft Teams, without a signed-in user. Does not allow sending messages.

Source: https://graphpermissions.merill.net/permission/Chat.ReadWrite.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read and write all chat messages
- Description: Allows an app to read and write all chat messages in Microsoft Teams, without a signed-in user.
- ID: 294ce7c9-31ba-490a-ad7d-97a7d075e4ed
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write all chat messages
- Description: Allows an app to read and write all one-to-one and group chats in Microsoft Teams, without a signed-in user. Does not allow sending messages.
- ID: 7e9a077b-3711-42b9-b7cb-5fa5f3f7fea7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (52)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats` | v1.0, beta | Application |  | Chat.ReadBasic.All (Application) | Get-MgChat, Get-MgBetaChat |
| GET | `/chats/{id}` | v1.0, beta | Application |  | ChatSettings.ReadWrite.Chat (Application) | Get-MgChat, Get-MgBetaChat |
| PATCH | `/chats/{id}` | v1.0, beta | Application |  | ChatSettings.ReadWrite.Chat (Application) | Update-MgChat, Update-MgBetaChat |
| GET | `/chats/{id}/members` | v1.0, beta | Application |  | Chat.Manage.Chat (Application) | Get-MgChatMember, Get-MgBetaChatMember |
| POST | `/chats/{id}/members` | v1.0, beta | Application |  | Chat.Manage.Chat (Application) | New-MgChatMember, New-MgBetaChatMember |
| GET | `/chats/{id}/members/{id}` | v1.0, beta | Application |  | ChatMember.Read.All (Application) | Get-MgChatMember, Get-MgBetaChatMember |
| GET | `/chats/{id}/messages` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessage, Get-MgBetaChatMessage |
| PATCH | `/chats/{id}/messages/{id}` | v1.0, beta | Application |  | Chat.UpdatePolicyViolation.All (Application) | Update-MgChatMessage, Update-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}/$value` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) |  |
| GET | `/chats/{id}/operations` | beta | Application |  | ChatSettings.Read.Chat (Application) | Get-MgBetaChatOperation |
| GET | `/chats/{id}/operations/{id}` | beta | Application |  | ChatSettings.Read.Chat (Application) | Get-MgBetaChatOperation |
| GET | `/chats/{id}/pinnedMessages` | v1.0, beta | Application | Application |  | Get-MgChatPinnedMessage, Get-MgBetaChatPinnedMessage |
| POST | `/chats/{id}/pinnedMessages` | v1.0, beta | Application | Application |  | New-MgChatPinnedMessage, New-MgBetaChatPinnedMessage |
| DELETE | `/chats/{id}/pinnedMessages/{id}` | v1.0, beta | Application | Application |  | Remove-MgChatPinnedMessage, Remove-MgBetaChatPinnedMessage |
| POST | `/chats/{id}/removeAllAccessForUser` | v1.0, beta | Delegated | Delegated |  | Remove-MgChatAccessForUser, Remove-MgBetaChatAccessForUser |
| GET | `/me/chats` | v1.0, beta | Application |  | Chat.ReadBasic.All (Application) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/me/chats/{id}` | v1.0, beta | Application |  | Chat.ReadBasic.WhereInstalled (Application) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/me/chats/{id}/messages` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/me/chats/{id}/messages/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/subscriptions` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}` | v1.0 | Application |  | Chat.UpdatePolicyViolation.All (Application) |  |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}/replies/{id}` | v1.0 | Application |  | Chat.UpdatePolicyViolation.All (Application) |  |
| GET | `/teams/{id}/channels/{id}/messages/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgTeamChannelMessage, Get-MgBetaTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgTeamChannelMessageReply, Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/users/{id}/chats` | v1.0, beta | Application |  | Chat.ReadBasic.All (Application) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/users/{id}/chats/{id}` | v1.0, beta | Application |  | Chat.ReadBasic.WhereInstalled (Application) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/users/{id}/chats/{id}/members` | v1.0, beta | Application |  | ChatMember.Read.All (Application) | Get-MgUserChatMember, Get-MgBetaUserChatMember |
| GET | `/users/{id}/chats/{id}/members/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgUserChatMember, Get-MgBetaUserChatMember |
| GET | `/users/{id}/chats/{id}/messages` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| GET | `/users/{id}/chats/getAllMessages` | v1.0, beta | Application |  | Chat.Read.All (Application) |  |
| GET | `/users/{id}/chats/getAllMessages/delta` | v1.0, beta | Application |  | Chat.Read.All (Application) |  |
| GET | `/users/{id}/chats/getAllRetainedMessages` | v1.0, beta | Application |  | Chat.Read.All (Application) | Get-MgUserChatRetainedMessage, Get-MgBetaUserChatRetainedMessage |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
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
- [pinnedChatMessageInfo](https://learn.microsoft.com/graph/api/resources/pinnedchatmessageinfo?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [teamworkUserIdentity](https://learn.microsoft.com/graph/api/resources/teamworkuseridentity?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
