# Teamwork.Read.All

> Allows the app to read the teamwork settings of the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Teamwork.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read organizational teamwork settings
- Description: Allows the app to read all teamwork settings of the organization without a signed-in user.
- ID: 75bcfbce-a647-4fba-ad51-b63d73b210f4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organizational teamwork settings
- Description: Allows the app to read the teamwork settings of the organization, on behalf of the signed-in user.
- ID: 594f4bb6-c083-4cf9-8aa8-213823bdf351
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamwork, Get-MgBetaTeamwork |

## Data it exposes

- [teamwork](https://learn.microsoft.com/graph/api/resources/teamwork?view=graph-rest-1.0)
