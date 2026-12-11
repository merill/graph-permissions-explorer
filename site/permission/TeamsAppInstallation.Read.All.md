# TeamsAppInstallation.Read.All

> Allows the app to read the Teams apps that are installed in any scope, without a signed-in user. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read installed Teams apps for all installation scopes
- Description: Allows the app to read the Teams apps that are installed in any scope, without a signed-in user. Does not give the ability to read application-specific settings.
- ID: 0fdf35a5-82f8-41ff-9ded-0b761cc73512
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Chat (Application) |  |
| GET | `/chats/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForChat.All (Application) | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| GET | `/chats/{id}/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForChat.All (Application) | Get-MgChatInstalledApp, Get-MgBetaChatInstalledApp |
| GET | `/chats/{id}/permissionGrants` | beta | Application |  | TeamsAppInstallation.Read.Chat (Application) | Get-MgBetaChatPermissionGrant |
| GET | `/teams/{id}/channels/{id}/enabledApps` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/channels/{id}/enabledApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/teams/{id}/permissiongrants` | v1.0, beta | Application |  | TeamsAppInstallation.Read.Group (Application) | Get-MgTeamPermissionGrant, Get-MgBetaTeamPermissionGrant |
| GET | `/users/{id}/teamwork/installedApps` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}/chat` | v1.0, beta | Application |  | TeamsAppInstallation.ReadForUser.All (Application) | Get-MgUserTeamworkInstalledAppChat, Get-MgBetaUserTeamworkInstalledAppChat |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsAppPermissionSet](https://learn.microsoft.com/graph/api/resources/teamsapppermissionset?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
