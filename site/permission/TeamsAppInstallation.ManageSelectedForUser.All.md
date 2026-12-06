# TeamsAppInstallation.ManageSelectedForUser.All

> Allows the app to read, install, upgrade, and uninstall selected Teams apps in any user account, without a signed-in user. Gives the ability to manage permission grants for accessing those specific users' data.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ManageSelectedForUser.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Manage installation and permission grants of selected Teams apps for all user accounts
- Description: Allows the app to read, install, upgrade, and uninstall selected Teams apps in any user account, without a signed-in user. Gives the ability to manage permission grants for accessing those specific users' data.
- ID: e97a9235-5b3c-43c4-b37d-6786a173fae4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.ManageSelectedForTeam.All (Application) |  |
| GET | `/users/{id}/permissionGrants` | v1.0, beta | Application |  |  |  |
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
