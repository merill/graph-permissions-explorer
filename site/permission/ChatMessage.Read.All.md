# ChatMessage.Read.All

> Allows the app to read all one-to-one and group chats messages in Microsoft Teams, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/ChatMessage.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all chat messages
- Description: Allows the app to read all one-to-one and group chats messages in Microsoft Teams, without a signed-in user.
- ID: b9bb2381-47a4-46cd-aafb-00cb12f68504
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}/$value` | v1.0, beta | Application |  | ChatMessage.Read.Chat (Application) |  |
| GET | `/chats/{id}/pinnedMessages` | v1.0, beta | Application | Application |  | Get-MgChatPinnedMessage, Get-MgBetaChatPinnedMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents/{id}` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents/{id}` | beta | Application |  | ChatMessage.Read.Chat (Application) | Get-MgBetaTeamChannelMessageReplyHostedContent |

## Data it exposes

- [change-notifications-api-overview](https://learn.microsoft.com/graph/api/resources/change-notifications-api-overview?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [chatMessageHostedContent](https://learn.microsoft.com/graph/api/resources/chatmessagehostedcontent?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
