# Chat.ManageDeletion.All

> Allows the app to delete and recover deleted chats, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Chat.ManageDeletion.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Delete and recover deleted chats
- Description: Allows the app to delete and recover deleted chats, without a signed-in user.
- ID: 9c7abde0-eacd-4319-bf9e-35994b1a1717
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Delete and recover deleted chats
- Description: Allows the app to delete and recover deleted chats, on behalf of the signed-in user.
- ID: bb64e6fc-6b6d-4752-aea0-dd922dbba588
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/chats/{id}` | v1.0, beta | Application, Delegated | Delegated | Chat.ManageDeletion.Chat (Application) | Remove-MgChat, Remove-MgBetaChat |
| GET | `/teamwork/deletedChats/{id}` | v1.0, beta | Application, Delegated | Delegated | Chat.ManageDeletion.Chat (Application) | Get-MgTeamworkDeletedChat, Get-MgBetaTeamworkDeletedChat |
| POST | `/teamwork/deletedChats/{id}/undoDelete` | v1.0, beta | Application, Delegated | Delegated | Chat.ManageDeletion.Chat (Application) | Undo-MgTeamworkDeletedChatDelete, Undo-MgBetaTeamworkDeletedChatDelete |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [deletedChat](https://learn.microsoft.com/graph/api/resources/deletedchat?view=graph-rest-1.0)
