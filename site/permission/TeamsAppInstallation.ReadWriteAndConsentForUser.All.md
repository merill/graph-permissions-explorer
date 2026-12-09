# TeamsAppInstallation.ReadWriteAndConsentForUser.All

> Allows the app to read, install, upgrade, and uninstall Teams apps in any user account, without a signed-in user. Gives the ability to manage permission grants for accessing those specific users' data.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteAndConsentForUser.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Manage installation and permission grants of Teams apps in a user account
- Description: Allows the app to read, install, upgrade, and uninstall Teams apps in any user account, without a signed-in user. Gives the ability to manage permission grants for accessing those specific users' data.
- ID: 32ca478f-f89e-41d0-aaf8-101deb7da510
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) |  |
| GET | `/users/{id}/permissionGrants` | v1.0, beta | Application |  | TeamsAppInstallation.ManageSelectedForUser.All (Application) |  |
| GET | `/users/{id}/teamwork/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| POST | `/users/{id}/teamwork/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForUser.All (Application) | New-MgUserTeamworkInstalledApp, New-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| DELETE | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForUser.All (Application) | Remove-MgUserTeamworkInstalledApp, Remove-MgBetaUserTeamworkInstalledApp |
| POST | `/users/{id}/teamwork/installedApps/{id}/upgrade` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForUser.All (Application) |  |

## Data it exposes

- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
