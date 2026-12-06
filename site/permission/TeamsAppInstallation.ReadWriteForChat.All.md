# TeamsAppInstallation.ReadWriteForChat.All

> Allows the app to read, install, upgrade, and uninstall Teams apps in any chat, without a signed-in user. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteForChat.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Manage Teams apps for all chats
- Description: Allows the app to read, install, upgrade, and uninstall Teams apps in any chat, without a signed-in user. Does not give the ability to read application-specific settings.
- ID: 9e19bae1-2623-4c4f-ab6e-2664615ff9a0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) |  |
| GET | `/chats/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForChat.All (Application) | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForChat.All (Application) | New-MgChatInstalledApp, New-MgBetaChatInstalledApp |
| GET | `/chats/{id}/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForChat.All (Application) | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| DELETE | `/chats/{id}/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForChat.All (Application) | Remove-MgChatInstalledApp, Remove-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps/{id}/upgrade` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForChat.All (Application) | Update-MgChatInstalledApp, Update-MgBetaChatInstalledApp |
| GET | `/chats/{id}/permissionGrants` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) | Get-MgChatPermissionGrant, Get-MgBetaChatPermissionGrant |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
