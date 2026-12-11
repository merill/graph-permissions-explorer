# TeamsTab.ReadWriteSelfForChat

> Allows a Teams app to read, install, upgrade, and uninstall its own tabs in chats the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWriteSelfForChat.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Allow the Teams app to manage only its own tabs in chats
- Description: Allows a Teams app to read, install, upgrade, and uninstall its own tabs in chats the signed-in user can access.
- ID: 0c219d04-3abf-47f7-912d-5cca239e90e6
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/tabs` | v1.0, beta | Delegated |  |  | Get-MgChatTab, Get-MgBetaChatTab |
| POST | `/chats/{id}/tabs` | v1.0, beta | Delegated |  | TeamsTab.Create (Delegated) | New-MgChatTab, New-MgBetaChatTab |
| GET | `/chats/{id}/tabs/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatTab, Get-MgBetaChatTab |
| PATCH | `/chats/{id}/tabs/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgChatTab, Update-MgBetaChatTab |
| DELETE | `/chats/{id}/tabs/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgChatTab, Remove-MgBetaChatTab |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
