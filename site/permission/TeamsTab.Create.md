# TeamsTab.Create

> Allows the app to create tabs in any team in Microsoft Teams, on behalf of the signed-in user. This does not grant the ability to read, modify or delete tabs after they are created, or give access to the content inside the tabs.

Source: https://graphpermissions.merill.net/permission/TeamsTab.Create.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Create tabs in Microsoft Teams.
- Description: Allows the app to create tabs in any team in Microsoft Teams, without a signed-in user. This does not grant the ability to read, modify or delete tabs after they are created, or give access to the content inside the tabs.
- ID: 49981c42-fd7b-4530-be03-e77b21aed25e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Create tabs in Microsoft Teams.
- Description: Allows the app to create tabs in any team in Microsoft Teams, on behalf of the signed-in user. This does not grant the ability to read, modify or delete tabs after they are created, or give access to the content inside the tabs.
- ID: a9ff19c2-f369-4a95-9a25-ba9d460efc8e
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/chats/{id}/tabs` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgChatTab, New-MgBetaChatTab |
| POST | `/teams/{id}/channels/{id}/tabs` | v1.0, beta | Application, Delegated | Delegated | TeamsTab.Create.Group (Application) | New-MgBetaTeamChannelTab, New-MgTeamChannelTab |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
