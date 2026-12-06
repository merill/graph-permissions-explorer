# TeamsTab.ReadWriteForChat

> Allows a Teams app to read, install, upgrade, and uninstall all tabs in chats the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWriteForChat.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Allow the Teams app to manage all tabs in chats
- Description: Allows a Teams app to read, install, upgrade, and uninstall all tabs in chats the signed-in user can access.
- ID: ee928332-e9c2-4747-b4a0-f8c164b68de6
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/tabs` | v1.0, beta | Delegated |  |  | Get-MgChatTab, Get-MgBetaChatTab |
| POST | `/chats/{id}/tabs` | v1.0, beta | Delegated |  | TeamsTab.Create (Delegated) | New-MgChatTab, New-MgBetaChatTab |
| GET | `/chats/{id}/tabs/{id}` | v1.0, beta | Delegated |  | TeamsTab.ReadWriteSelfForChat (Delegated) | Get-MgChatTab, Get-MgBetaChatTab |
| PATCH | `/chats/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.ReadWriteSelfForChat.All (Application), TeamsTab.ReadWriteSelfForChat (Delegated) | Update-MgChatTab, Update-MgBetaChatTab |
| DELETE | `/chats/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.ReadWriteSelfForChat.All (Application), TeamsTab.ReadWriteSelfForChat (Delegated) | Remove-MgChatTab, Remove-MgBetaChatTab |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
