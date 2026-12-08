# Chat.ManageDeletion.Chat

> 

Source: https://graphpermissions.merill.net/permission/Chat.ManageDeletion.Chat.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/chats/{id}` | v1.0, beta | Application | Application |  | Remove-MgChat, Remove-MgBetaChat |
| GET | `/teamwork/deletedChats/{id}` | v1.0, beta | Application | Application |  | Get-MgTeamworkDeletedChat, Get-MgBetaTeamworkDeletedChat |
| POST | `/teamwork/deletedChats/{id}/undoDelete` | v1.0, beta | Application | Application |  | Undo-MgTeamworkDeletedChatDelete, Undo-MgBetaTeamworkDeletedChatDelete |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [deletedChat](https://learn.microsoft.com/graph/api/resources/deletedchat?view=graph-rest-1.0)
