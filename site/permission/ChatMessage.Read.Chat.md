# ChatMessage.Read.Chat

> 

Source: https://graphpermissions.merill.net/permission/ChatMessage.Read.Chat.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/messages` | v1.0, beta | Application | Application |  | Get-MgChatMessage, Get-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}` | v1.0, beta | Application | Application |  | Get-MgChatMessage, Get-MgBetaChatMessage |
| GET | `/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application | Application |  | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application | Application |  | Get-MgChatMessageHostedContent, Get-MgBetaChatMessageHostedContent |
| GET | `/chats/{id}/messages/{id}/hostedcontents/{id}/$value` | v1.0, beta | Application | Application |  |  |
| GET | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Application | Application |  | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application | Application |  | Get-MgChatMessageReply, Get-MgBetaChatMessageReply |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents` | v1.0, beta | Application | Application |  | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}` | v1.0, beta | Application | Application |  | Get-MgChatMessageReplyHostedContent, Get-MgBetaChatMessageReplyHostedContent |
| GET | `/chats/{id}/messages/{id}/replies/{id}/hostedcontents/{id}/$value` | v1.0, beta | Application | Application |  |  |
| GET | `/me/chats/{id}/messages` | v1.0, beta | Application | Application |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/me/chats/{id}/messages/{id}` | v1.0, beta | Application | Application |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}` | beta | Application | Application |  | Get-MgBetaTeamChannelMessage |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents` | beta | Application | Application |  | Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/hostedContents/{id}` | beta | Application | Application |  | Get-MgBetaTeamChannelMessageHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies` | beta | Application | Application |  | Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | beta | Application | Application |  | Get-MgBetaTeamChannelMessageReply |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents` | beta | Application | Application |  | Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/hostedContents/{id}` | beta | Application | Application |  | Get-MgBetaTeamChannelMessageReplyHostedContent |
| GET | `/users/{id}/chats/{id}/messages` | v1.0, beta | Application | Application |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}` | v1.0, beta | Application | Application |  | Get-MgAllUserChatMessage, Get-MgBetaAllUserChatMessage |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents` | v1.0, beta | Application | Application |  | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |
| GET | `/users/{id}/chats/{id}/messages/{id}/hostedcontents/{id}` | v1.0, beta | Application | Application |  | Get-MgUserChatMessageHostedContent, Get-MgBetaUserChatMessageHostedContent |

## Data it exposes

- [change-notifications-api-overview](https://learn.microsoft.com/graph/api/resources/change-notifications-api-overview?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [chatMessageHostedContent](https://learn.microsoft.com/graph/api/resources/chatmessagehostedcontent?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
