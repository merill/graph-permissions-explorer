# TeamsAppInstallation.ReadForChat

> Allows the app to read the Teams apps that are installed in chats the signed-in user can access. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadForChat.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read installed Teams apps in chats
- Description: Allows the app to read the Teams apps that are installed in chats the signed-in user can access. Does not give the ability to read application-specific settings.
- ID: bf3fbf03-f35f-4e93-963e-47e4d874c37a
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/installedApps` | v1.0, beta | Delegated | Delegated |  | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| GET | `/chats/{id}/installedApps/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| GET | `/chats/{id}/permissionGrants` | v1.0, beta | Delegated |  |  | Get-MgChatPermissionGrant, Get-MgBetaChatPermissionGrant |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
