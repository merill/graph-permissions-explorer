# TeamworkCustomEmoji.Create

> Create custom emoji on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkCustomEmoji.Create.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Create custom emoji
- Description: Create custom emoji on behalf of the signed-in user.
- ID: 72464cd4-58fd-4116-8a9e-b74757574757
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teamwork/messaging/customemoji` | beta | Delegated | Delegated |  |  |
| DELETE | `/teamwork/messaging/customemoji/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/teamwork/messaging/customEmojis` | beta | Delegated | Delegated |  | New-MgBetaTeamworkMessagingCustomEmoji |
| DELETE | `/teamwork/messaging/customEmojis/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaTeamworkMessagingCustomEmoji |

## Data it exposes

- [teamworkCustomEmoji](https://learn.microsoft.com/graph/api/resources/teamworkcustomemoji?view=graph-rest-1.0)
