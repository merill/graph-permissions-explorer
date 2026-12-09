# TeamsTab.ReadWrite.All

> Read and write tabs in any team in Microsoft Teams, on behalf of the signed-in user. This does not give access to the content inside the tabs.

Source: https://graphpermissions.merill.net/permission/TeamsTab.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write tabs in Microsoft Teams.
- Description: Read and write tabs in any team in Microsoft Teams, without a signed-in user. This does not give access to the content inside the tabs.
- ID: a96d855f-016b-47d7-b51c-1218a98d791c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write tabs in Microsoft Teams.
- Description: Read and write tabs in any team in Microsoft Teams, on behalf of the signed-in user. This does not give access to the content inside the tabs.
- ID: b98bfd41-87c6-45cc-b104-e2de4f0dafb9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.All (Application) | Get-MgChatTab, Get-MgBetaChatTab |
| POST | `/chats/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Create (Application) | New-MgChatTab, New-MgBetaChatTab |
| GET | `/chats/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.All (Application), TeamsTab.ReadWriteSelfForChat (Delegated) | Get-MgChatTab, Get-MgBetaChatTab |
| PATCH | `/chats/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.ReadWriteSelfForChat.All (Application), TeamsTab.ReadWriteSelfForChat (Delegated) | Update-MgChatTab, Update-MgBetaChatTab |
| DELETE | `/chats/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.ReadWriteSelfForChat.All (Application), TeamsTab.ReadWriteSelfForChat (Delegated) | Remove-MgChatTab, Remove-MgBetaChatTab |
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| POST | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated |  | TeamsTab.Create.Group (Application), TeamsTab.Create (Delegated) | New-MgBetaTeamChannelTab, New-MgTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.Read.Group (Application), TeamsTab.Read.All (Delegated) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| PATCH | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.ReadWrite.Group (Application), TeamsTab.ReadWriteSelfForTeam (Delegated) | Update-MgTeamChannelTab, Update-MgBetaTeamChannelTab |
| DELETE | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated |  | TeamsTab.Delete.Group (Application), TeamsTab.ReadWriteSelfForTeam (Delegated) | Remove-MgTeamChannelTab, Remove-MgBetaTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
