# Group-Conversation.ReadWrite.All

> Allows the app to read and write group conversations that the signed-in user has access to.

Source: https://graphpermissions.merill.net/permission/Group-Conversation.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all group conversations
- Description: Allows the app to read and write conversations of the groups this app has access to without a signed-in user.
- ID: 6679c91b-820a-4900-ab47-e97b197a89c4
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write group conversations
- Description: Allows the app to read and write group conversations that the signed-in user has access to.
- ID: 302bcbb5-855a-4e49-ae20-94a331b0281e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversation, Get-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations` | v1.0, beta | Delegated | Delegated |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaGroupConversation |
| DELETE | `/groups/{id}/conversations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupConversation, Remove-MgBetaGroupConversation |
| GET | `/groups/{id}/conversations/{id}/threads` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| POST | `/groups/{id}/conversations/{id}/threads` | v1.0, beta | Delegated | Delegated |  | New-MgGroupConversationThread, New-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupConversationThread, Get-MgBetaGroupConversationThread |
| PATCH | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroupConversationThread, Update-MgBetaGroupConversationThread |
| DELETE | `/groups/{id}/conversations/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupConversationThread, Remove-MgBetaGroupConversationThread |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupConversationThreadPost, Get-MgBetaGroupConversationThreadPost |
| GET | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupConversationThreadPostAttachment, Get-MgBetaGroupConversationThreadPostAttachment |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardGroupConversationThreadPost, Invoke-MgBetaForwardGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| GET | `/groups/{id}/threads` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupThread, Get-MgBetaGroupThread |
| POST | `/groups/{id}/threads` | v1.0, beta | Delegated | Delegated |  | New-MgGroupThread, New-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupThread, Get-MgBetaGroupThread |
| PATCH | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroupThread, Update-MgBetaGroupThread |
| DELETE | `/groups/{id}/threads/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupThread, Remove-MgBetaGroupThread |
| GET | `/groups/{id}/threads/{id}/posts` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}` | v1.0, beta | Application, Delegated |  | Group-Conversation.Read.All (Application) | Get-MgGroupThreadPost, Get-MgBetaGroupThreadPost |
| GET | `/groups/{id}/threads/{id}/posts/{id}/attachments` | v1.0, beta | Delegated |  | Group-Conversation.Read.All (Delegated) | Get-MgGroupThreadPostAttachment, Get-MgBetaGroupThreadPostAttachment |
| POST | `/groups/{id}/threads/{id}/posts/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardGroupThreadPost, Invoke-MgBetaForwardGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Delegated | Delegated |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |

## Data it exposes

- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [recipient](https://learn.microsoft.com/graph/api/resources/recipient?view=graph-rest-1.0)
