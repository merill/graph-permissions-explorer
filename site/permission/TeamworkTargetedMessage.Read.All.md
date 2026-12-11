# TeamworkTargetedMessage.Read.All

> Allows the app to read all group chat or channel targeted messages in Microsoft Teams.

Source: https://graphpermissions.merill.net/permission/TeamworkTargetedMessage.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all targeted messages of group chat or channel
- Description: Allows the app to read all group chat or channel targeted messages in Microsoft Teams.
- ID: b0cfd829-be18-4b31-bb0e-ec1df8197ba3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/teamwork/getAllRetainedTargetedMessages` | v1.0, beta | Application | Application |  | Get-MgUserTeamworkRetainedTargetedMessage, Get-MgBetaUserTeamworkRetainedTargetedMessage |
| GET | `/users/{id}/teamwork/getAllTargetedMessages` | v1.0, beta | Application | Application |  | Get-MgUserTeamworkTargetedMessage, Get-MgBetaUserTeamworkTargetedMessage |

## Data it exposes

- [targetedChatMessage](https://learn.microsoft.com/graph/api/resources/targetedchatmessage?view=graph-rest-1.0)
