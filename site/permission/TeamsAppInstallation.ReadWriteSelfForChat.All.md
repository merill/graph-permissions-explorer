# TeamsAppInstallation.ReadWriteSelfForChat.All

> Allows a Teams app to read, install, upgrade, and uninstall itself for any chat, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteSelfForChat.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Allow the Teams app to manage itself for all chats
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself for any chat, without a signed-in user.
- ID: 73a45059-f39c-4baf-9182-4954ac0e55cf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/installedApps` | v1.0, beta | Application | Application |  | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps` | v1.0, beta | Application | Application |  | New-MgChatInstalledApp, New-MgBetaChatInstalledApp |
| GET | `/chats/{id}/installedApps/{id}` | v1.0, beta | Application | Application |  | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| DELETE | `/chats/{id}/installedApps/{id}` | v1.0, beta | Application | Application |  | Remove-MgChatInstalledApp, Remove-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps/{id}/upgrade` | v1.0, beta | Application | Application |  | Update-MgChatInstalledApp, Update-MgBetaChatInstalledApp |
| GET | `/chats/{id}/permissionGrants` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) | Get-MgChatPermissionGrant, Get-MgBetaChatPermissionGrant |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
