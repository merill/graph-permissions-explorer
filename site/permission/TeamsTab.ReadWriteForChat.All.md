# TeamsTab.ReadWriteForChat.All

> Allows a Teams app to read, install, upgrade, and uninstall all tabs for any chat, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWriteForChat.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Allow the Teams app to manage all tabs for all chats
- Description: Allows a Teams app to read, install, upgrade, and uninstall all tabs for any chat, without a signed-in user.
- ID: fd9ce730-a250-40dc-bd44-8dc8d20f39ea
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/tabs` | v1.0, beta | Application |  | TeamsTab.Read.All (Application) | Get-MgChatTab, Get-MgBetaChatTab |
| POST | `/chats/{id}/tabs` | v1.0, beta | Application |  | TeamsTab.Create (Application) | New-MgChatTab, New-MgBetaChatTab |
| GET | `/chats/{id}/tabs/{id}` | v1.0, beta | Application |  | TeamsTab.Read.All (Application) | Get-MgChatTab, Get-MgBetaChatTab |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
