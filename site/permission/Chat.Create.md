# Chat.Create

> Allows the app to create chats on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Chat.Create.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Create chats
- Description: Allows the app to create chats without a signed-in user. 
- ID: d9c48af6-9ad9-47ad-82c3-63757137b9af
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Create chats
- Description: Allows the app to create chats on behalf of the signed-in user.
- ID: 38826093-1258-4dea-98f0-00003be2b8d0
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/chats` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgChat, New-MgBetaChat |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
