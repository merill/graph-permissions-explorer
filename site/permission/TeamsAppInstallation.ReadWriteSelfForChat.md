# TeamsAppInstallation.ReadWriteSelfForChat

> Allows a Teams app to read, install, upgrade, and uninstall itself in chats the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteSelfForChat.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Allow the Teams app to manage itself in chats
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself in chats the signed-in user can access.
- ID: 0ce33576-30e8-43b7-99e5-62f8569a4002
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/installedApps` | v1.0, beta | Delegated | Delegated |  | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps` | v1.0, beta | Delegated | Delegated |  | New-MgChatInstalledApp, New-MgBetaChatInstalledApp |
| GET | `/chats/{id}/installedApps/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| DELETE | `/chats/{id}/installedApps/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgChatInstalledApp, Remove-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps/{id}/upgrade` | v1.0, beta | Delegated | Delegated |  | Update-MgChatInstalledApp, Update-MgBetaChatInstalledApp |
| GET | `/chats/{id}/permissionGrants` | v1.0, beta | Delegated |  |  | Get-MgChatPermissionGrant, Get-MgBetaChatPermissionGrant |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
