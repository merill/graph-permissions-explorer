# Group-Conversation.Read.All

> Allows the app to read group conversations that the signed-in user has access to.

Source: https://graphpermissions.merill.net/permission/Group-Conversation.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all group conversations
- Description: Allows the app to read conversations of the groups this app has access to without a signed-in user.
- ID: 4f0a8235-6f6f-4ec7-9500-34b452a4a0c3
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read group conversations
- Description: Allows the app to read group conversations that the signed-in user has access to.
- ID: c92fbbc2-50e0-4842-93ef-385c3293ea3d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupConversation, Get-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}/threads` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupConversationThreadPostAttachment, Get-MgBetaGroupConversationThreadPostAttachment |
| GET | `/groups/{id}/threads` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupThread, Get-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupThread, Get-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupThreadPostAttachment, Get-MgBetaGroupThreadPostAttachment |

## Data it exposes

- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
