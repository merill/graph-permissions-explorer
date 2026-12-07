# ResourceSpecificPermissionGrant.ReadForTeam.All

> Allows the app to read the resource specific permissions granted on the team without a signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourceSpecificPermissionGrant.ReadForTeam.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read resource specific permissions granted on a team
- Description: Allows the app to read the resource specific permissions granted on the team without a signed-in user.
- ID: ad4600ae-d900-42cb-a9a2-2415d05593d0
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/permissiongrants` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |
