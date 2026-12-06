# TeamsTab.Read.All

> Read the names and settings of tabs inside any team in Microsoft Teams, on behalf of the signed-in user. This does not give access to the content inside the tabs.

Source: https://graphpermissions.merill.net/permission/TeamsTab.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read tabs in Microsoft Teams.
- Description: Read the names and settings of tabs inside any team in Microsoft Teams, without a signed-in user. This does not give access to the content inside the tabs.
- ID: 46890524-499a-4bb2-ad64-1476b4f3e1cf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read tabs in Microsoft Teams.
- Description: Read the names and settings of tabs inside any team in Microsoft Teams, on behalf of the signed-in user. This does not give access to the content inside the tabs.
- ID: 59dacb05-e88d-4c13-a684-59f1afc8cc98
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/tabs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgChatTab, Get-MgBetaChatTab |
| GET | `/chats/{id}/tabs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgChatTab, Get-MgBetaChatTab |
| GET | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated | Delegated | TeamsTab.Read.Group (Application) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |
| GET | `/teams/{id}/channels/{id}/tabs/{id}` | v1.0, beta | Application, Delegated | Delegated | TeamsTab.Read.Group (Application) | Get-MgTeamChannelTab, Get-MgBetaTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
