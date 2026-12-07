# TeamsAppInstallation.ReadForUser

> Allows the app to read the Teams apps that are installed for the signed-in user. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadForUser.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read user's installed Teams apps
- Description: Allows the app to read the Teams apps that are installed for the signed-in user. Does not give the ability to read application-specific settings.
- ID: c395395c-ff9a-4dba-bc1f-8372ba9dca84
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teams/{id}/channels/{id}/enabledApps/{id}` | v1.0, beta | Delegated |  |  | Get-MgTeamChannelEnabledApp, Get-MgBetaTeamChannelEnabledApp |
| GET | `/teams/{id}/installedApps/{id}` | v1.0, beta | Delegated |  |  | Get-MgTeamInstalledApp, Get-MgBetaTeamInstalledApp |
| GET | `/users/{id}/teamwork/installedApps` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTeamworkInstalledApp, Get-MgBetaUserTeamworkInstalledApp |
| GET | `/users/{id}/teamwork/installedApps/{id}/chat` | v1.0, beta | Delegated | Delegated |  | Get-MgUserTeamworkInstalledAppChat, Get-MgBetaUserTeamworkInstalledAppChat |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
