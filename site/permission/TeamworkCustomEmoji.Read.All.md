# TeamworkCustomEmoji.Read.All

> Read custom emoji without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkCustomEmoji.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read custom emoji
- Description: Read custom emoji without a signed-in user.
- ID: 1efa3d37-1703-4685-9a59-baf6296fb956
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/messaging/customemoji` | beta | Application | Application |  |  |
| GET | `/teamwork/messaging/customemoji/{id}` | beta | Application | Application |  |  |
| GET | `/teamwork/messaging/customemoji/{id}/$value` | beta | Application | Application |  |  |
| GET | `/teamwork/messaging/customEmojis` | beta | Application | Application |  | Get-MgBetaTeamworkMessagingCustomEmoji |
| GET | `/teamwork/messaging/customEmojis/{id}` | beta | Application | Application |  | Get-MgBetaTeamworkMessagingCustomEmoji |
| GET | `/teamwork/messaging/customEmojis/{id}/$value` | beta | Application | Application |  |  |

## Data it exposes

- [teamworkCustomEmoji](https://learn.microsoft.com/graph/api/resources/teamworkcustomemoji?view=graph-rest-1.0)
