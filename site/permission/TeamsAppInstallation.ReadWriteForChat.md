# TeamsAppInstallation.ReadWriteForChat

> Allows the app to read, install, upgrade, and uninstall Teams apps in chats the signed-in user can access. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteForChat.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Manage installed Teams apps in chats
- Description: Allows the app to read, install, upgrade, and uninstall Teams apps in chats the signed-in user can access. Does not give the ability to read application-specific settings.
- ID: aa85bf13-d771-4d5d-a9e6-bca04ce44edf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForChat (Delegated) | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForChat (Delegated) | New-MgChatInstalledApp, New-MgBetaChatInstalledApp |
| GET | `/chats/{id}/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForChat (Delegated) | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| DELETE | `/chats/{id}/installedApps/{id}` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForChat (Delegated) | Remove-MgChatInstalledApp, Remove-MgBetaChatInstalledApp |
| POST | `/chats/{id}/installedApps/{id}/upgrade` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadWriteSelfForChat (Delegated) | Update-MgChatInstalledApp, Update-MgBetaChatInstalledApp |
| GET | `/chats/{id}/permissionGrants` | v1.0, beta | Delegated |  | TeamsAppInstallation.ReadForChat (Delegated) | Get-MgChatPermissionGrant, Get-MgBetaChatPermissionGrant |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
