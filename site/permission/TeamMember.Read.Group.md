# TeamMember.Read.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamMember.Read.Group.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/members/{id}` | v1.0, beta | Application |  |  | Get-MgChatMember, Get-MgBetaChatMember |
| GET | `/teams/{id}/channels/{id}/members/{id}` | v1.0 | Application |  |  |  |
| GET | `/teams/{id}/members` | v1.0, beta | Application | Application |  | Get-MgTeamMember, Get-MgBetaTeamMember |
| GET | `/teams/{id}/members/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamMember, Get-MgBetaTeamMember |
| GET | `/users/{id}/chats/{id}/members/{id}` | v1.0, beta | Application |  | ChatMember.Read.Chat (Application) | Get-MgUserChatMember, Get-MgBetaUserChatMember |

## Data it exposes

- [aadUserConversationMember](https://learn.microsoft.com/graph/api/resources/aaduserconversationmember?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
