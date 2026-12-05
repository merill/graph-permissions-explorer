# UserTeamwork.Read

> Allows the app to read the teamwork settings of the signed-in user.

Source: https://graphpermissions.merill.net/permission/UserTeamwork.Read.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read user teamwork settings
- Description: Allows the app to read the teamwork settings of the signed-in user.
- ID: 834bcc1c-762f-41b0-bb91-1cdc323ee4bf
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/teamwork` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTeamwork, Get-MgBetaUserTeamwork |

## Data it exposes

- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userTeamwork](https://learn.microsoft.com/graph/api/resources/userteamwork?view=graph-rest-1.0)
