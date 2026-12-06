# TeamworkCustomEmoji.Create.All

> Create custom emoji without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkCustomEmoji.Create.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Create custom emoji
- Description: Create custom emoji without a signed-in user.
- ID: 85643b08-0e25-4d99-9d68-04ba0fef9740
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teamwork/messaging/customemoji` | beta | Application | Application |  |  |
| DELETE | `/teamwork/messaging/customemoji/{id}` | beta | Application | Application |  |  |
| POST | `/teamwork/messaging/customEmojis` | beta | Application | Application |  | New-MgBetaTeamworkMessagingCustomEmoji |
| DELETE | `/teamwork/messaging/customEmojis/{id}` | beta | Application | Application |  | Remove-MgBetaTeamworkMessagingCustomEmoji |

## Data it exposes

- [teamworkCustomEmoji](https://learn.microsoft.com/graph/api/resources/teamworkcustomemoji?view=graph-rest-1.0)
