# TeamsAppInstallation.ReadWriteAndConsentSelfForUser

> Allows a Teams app to read, install, upgrade, and uninstall itself in user accounts, and manage its permission grants for accessing those specific users' data, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteAndConsentSelfForUser.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Allow the Teams app to manage itself and its permission grants in user accounts
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself in user accounts, and manage its permission grants for accessing those specific users' data, on behalf of the signed-in user.
- ID: 7a349935-c54d-44ab-ab66-1b460d315be7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/permissionGrants` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/teamwork/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForUser (Delegated) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| POST | `/users/{id}/teamwork/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForUser (Delegated) | New-MgUserTeamworkInstalledApp, New-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForUser (Delegated) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| DELETE | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForUser (Delegated) | Remove-MgUserTeamworkInstalledApp, Remove-MgBetaUserTeamworkInstalledApp |
| POST | `/users/{id}/teamwork/installedApps/{id}/upgrade` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForUser (Delegated) |  |

## Data it exposes

- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
