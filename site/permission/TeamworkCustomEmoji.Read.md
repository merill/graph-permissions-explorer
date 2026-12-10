# TeamworkCustomEmoji.Read

> Read custom emoji on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkCustomEmoji.Read.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read custom emoji
- Description: Read custom emoji on behalf of the signed-in user.
- ID: 89b231b1-414e-4dd4-bb87-d59906da4e05
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/messaging/customemoji` | beta | Delegated | Delegated |  |  |
| GET | `/teamwork/messaging/customemoji/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/teamwork/messaging/customemoji/{id}/$value` | beta | Delegated | Delegated |  |  |
| GET | `/teamwork/messaging/customEmojis` | beta | Delegated | Delegated |  | Get-MgBetaTeamworkMessagingCustomEmoji |
| GET | `/teamwork/messaging/customEmojis/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTeamworkMessagingCustomEmoji |
| GET | `/teamwork/messaging/customEmojis/{id}/$value` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [teamworkCustomEmoji](https://learn.microsoft.com/graph/api/resources/teamworkcustomemoji?view=graph-rest-1.0)
