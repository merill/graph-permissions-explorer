# TeamsTab.ReadWrite.Chat

> 

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWrite.Chat.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/chats/{id}/tabs` | v1.0, beta | Application |  |  | New-MgChatTab, New-MgBetaChatTab |
| GET | `/chats/{id}/tabs/{id}` | v1.0, beta | Application |  |  | Get-MgChatTab, Get-MgBetaChatTab |
| PATCH | `/chats/{id}/tabs/{id}` | v1.0, beta | Application |  |  | Update-MgChatTab, Update-MgBetaChatTab |
| DELETE | `/chats/{id}/tabs/{id}` | v1.0, beta | Application |  |  | Remove-MgChatTab, Remove-MgBetaChatTab |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
