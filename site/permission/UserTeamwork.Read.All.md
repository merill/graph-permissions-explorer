# UserTeamwork.Read.All

> Allows the app to read all user teamwork settings without a signed-in user.

Source: https://graphpermissions.merill.net/permission/UserTeamwork.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all user teamwork settings
- Description: Allows the app to read all user teamwork settings without a signed-in user.
- ID: fbcd7ef1-df0d-4e05-bb28-93424a89c6df
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/teamwork` | v1.0, beta | Application | Application |  | Get-MgUserTeamwork, Get-MgBetaUserTeamwork |

## Data it exposes

- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userTeamwork](https://learn.microsoft.com/graph/api/resources/userteamwork?view=graph-rest-1.0)
