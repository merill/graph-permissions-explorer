# ResourceSpecificPermissionGrant.ReadForTeam

> Allows the app to read the resource specific permissions granted on the team, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourceSpecificPermissionGrant.ReadForTeam.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read resource specific permissions granted on a team
- Description: Allows the app to read the resource specific permissions granted on the team, on behalf of the signed-in user.
- ID: eafad40c-bf7a-415a-b7f8-acdf5706b58f
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/permissiongrants` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |
