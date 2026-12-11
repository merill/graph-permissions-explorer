# TeamworkUserInteraction.Read.All

> Allows the app to read all of the possible Teams interactions between the signed-in user and other users

Source: https://graphpermissions.merill.net/permission/TeamworkUserInteraction.Read.All.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read all of the possible Teams interactions between the user and other users
- Description: Allows the app to read all of the possible Teams interactions between the signed-in user and other users
- ID: b4d26916-07e0-4daf-9096-9f6d9174aa96
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teamwork/determineIfInteractionIsAllowed` | beta | Delegated | Delegated |  | Invoke-MgBetaDetermineTeamworkIfInteractionIsAllowed |

## Data it exposes

- [emailIdentity](https://learn.microsoft.com/graph/api/resources/emailidentity?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [teamwork](https://learn.microsoft.com/graph/api/resources/teamwork?view=graph-rest-1.0)
- [teamworkUserIdentity](https://learn.microsoft.com/graph/api/resources/teamworkuseridentity?view=graph-rest-1.0)
