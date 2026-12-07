# TeamworkTargetedMessage.ReadWrite

> Allows the user to update group chat or channel targeted messages in Microsoft Teams.

Source: https://graphpermissions.merill.net/permission/TeamworkTargetedMessage.ReadWrite.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Update targeted messages belonging to the user
- Description: Allows the user to update group chat or channel targeted messages in Microsoft Teams.
- ID: 162354de-2885-4e5a-94fb-2f03019a65a8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/users/{id}/chats/{id}/targetedMessages/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserChatTargetedMessage, Remove-MgBetaUserChatTargetedMessage |
| POST | `/users/{id}/teamwork/deleteTargetedMessage` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserTeamworkTargetedMessage, Remove-MgBetaUserTeamworkTargetedMessage |

## Data it exposes

- [targetedChatMessage](https://learn.microsoft.com/graph/api/resources/targetedchatmessage?view=graph-rest-1.0)
