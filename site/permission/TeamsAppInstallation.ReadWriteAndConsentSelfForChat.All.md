# TeamsAppInstallation.ReadWriteAndConsentSelfForChat.All

> Allows a Teams app to read, install, upgrade, and uninstall itself for any chat, without a signed-in user, and manage its permission grants for accessing those specific chats' data.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteAndConsentSelfForChat.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Allow the Teams app to manage itself and its permission grants for all chats
- Description: Allows a Teams app to read, install, upgrade, and uninstall itself for any chat, without a signed-in user, and manage its permission grants for accessing those specific chats' data.
- ID: ba1ba90b-2d8f-487e-9f16-80728d85bb5c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForChat.All (Application) | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForChat.All (Application) | New-MgChatInstalledApp, New-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps/{id}/upgrade` | v1.0, beta | Application |  | TeamsAppInstallation.ReadWriteSelfForChat.All (Application) | Update-MgChatInstalledApp, Update-MgBetaChatInstalledApp |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
