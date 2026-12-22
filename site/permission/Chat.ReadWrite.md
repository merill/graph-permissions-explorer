# Chat.ReadWrite

> Allows an app to read and write 1 on 1 or group chats threads, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Chat.ReadWrite.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-22

## Permission types


### Delegated

- Display name: Read and write user chat messages
- Description: Allows an app to read and write 1 on 1 or group chats threads, on behalf of the signed-in user.
- ID: 9ff7295e-131b-4d94-90e1-69fde507ac11
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (74)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChat, Get-MgBetaChat |
| POST | `/chats` | v1.0, beta | Delegated |  | Chat.Create (Delegated) | New-MgChat, New-MgBetaChat |
| GET | `/chats/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChat, Get-MgBetaChat |
| PATCH | `/chats/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgChat, Update-MgBetaChat |
| POST | `/chats/{id}/hideForUser` | v1.0, beta | Delegated | Delegated |  | Hide-MgChatForUser, Hide-MgBetaChatForUser |
| POST | `/chats/{id}/markChatReadForUser` | v1.0, beta | Delegated | Delegated |  | Invoke-MgMarkChatReadForUser, Invoke-MgBetaMarkChatReadForUser |
| POST | `/chats/{id}/markChatUnreadForUser` | v1.0, beta | Delegated | Delegated |  | Invoke-MgMarkChatUnreadForUser, Invoke-MgBetaMarkChatUnreadForUser |
| GET | `/chats/{id}/members` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChatMember, Get-MgBetaChatMember |
| POST | `/chats/{id}/members` | v1.0, beta | Delegated |  |  | New-MgChatMember, New-MgBetaChatMember |
| GET | `/chats/{id}/members/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChatMember, Get-MgBetaChatMember |
| GET | `/chats/{id}/messages` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgChatMessage, Get-MgBetaChatMessage |
| POST | `/chats/{id}/messages` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | New-MgChatMessage, New-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessage, Get-MgBetaChatMessage |
| PATCH | `/chats/{id}/messages/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgChatMessage, Update-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| POST | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | New-MgChatMessageReply, New-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| PATCH | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgChatMessageReply, Update-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}/$value` | v1.0, beta | Delegated |  | Chat.Read (Delegated) |  |
| POST | `/chats/{id}/messages/{id}/replies/{id}/softdelete` | v1.0, beta | Delegated | Delegated |  | Invoke-MgSoftChatMessageReplyDelete, Invoke-MgBetaSoftChatMessageReplyDelete |
| POST | `/chats/{id}/messages/{id}/replies/{id}/undosoftdelete` | v1.0, beta | Delegated | Delegated |  | Undo-MgChatMessageReplySoftDelete, Undo-MgBetaChatMessageReplySoftDelete |
| GET | `/chats/{id}/operations` | beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgBetaChatOperation |
| GET | `/chats/{id}/operations/{id}` | beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgBetaChatOperation |
| GET | `/chats/{id}/pinnedMessages` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgChatPinnedMessage, Get-MgBetaChatPinnedMessage |
| POST | `/chats/{id}/pinnedMessages` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | New-MgChatPinnedMessage, New-MgBetaChatPinnedMessage |
| DELETE | `/chats/{id}/pinnedMessages/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgChatPinnedMessage, Remove-MgBetaChatPinnedMessage |
| POST | `/chats/{id}/unhideForUser` | v1.0, beta | Delegated | Delegated |  | Invoke-MgGraphChat, Invoke-MgBetaGraphChat |
| GET | `/me/chats` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/me/chats/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/me/chats/{id}/messages` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/me/chats/{id}/messages/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Delegated | Delegated |  | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Delegated | Delegated |  | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}/replies/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/members/{id}` | v1.0 | Delegated |  |  |  |
| GET | `/teams/{id}/channels/{id}/messages/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgTeamChannelMessage, Get-MgBetaTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgTeamChannelMessageHostedContent, Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies` | beta | Delegated |  | Chat.Read (Delegated) | Get-MgBetaTeamChannelMessageReply |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies` | beta | Delegated |  | ChatMessage.Send (Delegated) | New-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgTeamChannelMessageReply, Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgTeamChannelMessageReplyHostedContent, Get-MgBetaTeamChannelMessageReplyHostedContent |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/setReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Set-MgTeamChannelMessageReplyReaction, Set-MgBetaTeamChannelMessageReplyReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/softDelete` | v1.0, beta | Delegated | Delegated |  | Invoke-MgSoftTeamChannelMessageReplyDelete, Invoke-MgBetaSoftTeamChannelMessageReplyDelete |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/undoSoftDelete` | v1.0, beta | Delegated | Delegated |  | Undo-MgTeamChannelMessageReplySoftDelete, Undo-MgBetaTeamChannelMessageReplySoftDelete |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/unsetReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Clear-MgTeamChannelMessageReplyReaction, Clear-MgBetaTeamChannelMessageReplyReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/setReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Set-MgTeamChannelMessageReaction, Set-MgBetaTeamChannelMessageReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/softDelete` | v1.0, beta | Delegated | Delegated |  | Invoke-MgSoftTeamChannelMessageDelete, Invoke-MgBetaSoftTeamChannelMessageDelete |
| POST | `/teams/{id}/channels/{id}/messages/{id}/undoSoftDelete` | v1.0, beta | Delegated | Delegated |  | Undo-MgTeamChannelMessageSoftDelete, Undo-MgBetaTeamChannelMessageSoftDelete |
| POST | `/teams/{id}/channels/{id}/messages/{id}/unsetReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Clear-MgTeamChannelMessageReaction, Clear-MgBetaTeamChannelMessageReaction |
| GET | `/users/{id}/chats` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/users/{id}/chats/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChat, Get-MgBetaUserChat |
| GET | `/users/{id}/chats/{id}/members` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChatMember, Get-MgBetaUserChatMember |
| GET | `/users/{id}/chats/{id}/members/{id}` | v1.0, beta | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgUserChatMember, Get-MgBetaUserChatMember |
| GET | `/users/{id}/chats/{id}/messages` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Delegated |  | Chat.Read (Delegated) | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| POST | `/users/{id}/chats/{id}/messages/{id}/replies` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | New-MgUserChatMessageReply, New-MgBetaUserChatMessageReply |
| POST | `/users/{id}/chats/{id}/messages/{id}/setreaction` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | Set-MgUserChatMessageReaction, Set-MgBetaUserChatMessageReaction |
| POST | `/users/{id}/chats/{id}/messages/{id}/softdelete` | v1.0, beta | Delegated | Delegated |  | Invoke-MgSoftUserChatMessageDelete, Invoke-MgBetaSoftUserChatMessageDelete |
| POST | `/users/{id}/chats/{id}/messages/{id}/undosoftdelete` | v1.0, beta | Delegated | Delegated |  | Undo-MgUserChatMessageSoftDelete, Undo-MgBetaUserChatMessageSoftDelete |
| POST | `/users/{id}/chats/{id}/messages/{id}/unsetreaction` | v1.0, beta | Delegated |  | ChatMessage.Send (Delegated) | Clear-MgUserChatMessageReaction, Clear-MgBetaUserChatMessageReaction |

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
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [teamworkUserIdentity](https://learn.microsoft.com/graph/api/resources/teamworkuseridentity?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
