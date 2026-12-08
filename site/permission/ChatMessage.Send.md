# ChatMessage.Send

> Allows an app to send one-to-one and group chat messages in Microsoft Teams, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ChatMessage.Send.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Send user chat messages
- Description: Allows an app to send one-to-one and group chat messages in Microsoft Teams, on behalf of the signed-in user.
- ID: 116b7235-7cc6-461e-b163-8e55691d839e
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/chats/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgChatMessage, New-MgBetaChatMessage |
| POST | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Delegated | Delegated |  | New-MgChatMessageReply, New-MgBetaChatMessageReply |
| POST | `/chats/{id}/messages/forwardToChat` | beta | Delegated | Delegated |  | Invoke-MgBetaForwardChatMessageToChat |
| POST | `/chats/{id}/messages/replyWithQuote` | v1.0, beta | Delegated | Delegated |  | Invoke-MgGraphChatMessage, Invoke-MgBetaGraphChatMessage |
| POST | `/chats/{id}/pinnedMessages` | v1.0, beta | Delegated | Delegated |  | New-MgChatPinnedMessage, New-MgBetaChatPinnedMessage |
| POST | `/teams/{id}/channels/{id}/messages/{id}/forwardToChat` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies` | beta | Delegated | Delegated |  | New-MgBetaTeamChannelMessageReply |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/setReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Set-MgTeamChannelMessageReplyReaction, Set-MgBetaTeamChannelMessageReplyReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/unsetReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Clear-MgTeamChannelMessageReplyReaction, Clear-MgBetaTeamChannelMessageReplyReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/setReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Set-MgTeamChannelMessageReaction, Set-MgBetaTeamChannelMessageReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/unsetReaction` | v1.0, beta | Delegated |  | ChannelMessage.Send (Delegated) | Clear-MgTeamChannelMessageReaction, Clear-MgBetaTeamChannelMessageReaction |
| POST | `/teams/{id}/channels/{id}/messages/forwardToChat` | beta | Delegated | Delegated |  | Invoke-MgBetaForwardTeamChannelMessageToChat |
| POST | `/users/{id}/chats/{id}/messages/{id}/replies` | v1.0, beta | Delegated | Delegated |  | New-MgUserChatMessageReply, New-MgBetaUserChatMessageReply |
| POST | `/users/{id}/chats/{id}/messages/{id}/setreaction` | v1.0, beta | Delegated | Delegated |  | Set-MgUserChatMessageReaction, Set-MgBetaUserChatMessageReaction |
| POST | `/users/{id}/chats/{id}/messages/{id}/unsetreaction` | v1.0, beta | Delegated | Delegated |  | Clear-MgUserChatMessageReaction, Clear-MgBetaUserChatMessageReaction |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [forwardToChatResult](https://learn.microsoft.com/graph/api/resources/forwardtochatresult?view=graph-rest-1.0)
- [pinnedChatMessageInfo](https://learn.microsoft.com/graph/api/resources/pinnedchatmessageinfo?view=graph-rest-1.0)
