# Channel.Delete.All

> Delete channels in any team, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Channel.Delete.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Delete channels
- Description: Delete channels in any team, without a signed-in user.
- ID: 6a118a39-1227-45d4-af0c-ea7b40d210bc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Delete channels
- Description: Delete channels in any team, on behalf of the signed-in user.
- ID: cc83893a-e232-4723-b5af-bd0b01bcfe65
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/teams/{id}/channels/{id}` | v1.0, beta | Application, Delegated | Delegated | Channel.Delete.Group (Application) | Remove-MgTeamChannel, Remove-MgBetaTeamChannel |
| DELETE | `/teams/{id}/incomingchannels/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/teams/{id}/incomingChannels/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
