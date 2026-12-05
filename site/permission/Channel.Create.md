# Channel.Create

> Create channels in any team, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Channel.Create.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Create channels
- Description: Create channels in any team, without a signed-in user.
- ID: f3a65bd4-b703-46df-8f7e-0174fea562aa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Create channels
- Description: Create channels in any team, on behalf of the signed-in user.
- ID: 101147cf-4178-4455-9d58-02b5c164e759
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teams/{id}/channels` | v1.0, beta | Application, Delegated | Delegated | Channel.Create.Group (Application) | New-MgTeamChannel, New-MgBetaTeamChannel |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
