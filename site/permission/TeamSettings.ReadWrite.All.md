# TeamSettings.ReadWrite.All

> Read and change all teams' settings, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamSettings.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and change all teams' settings
- Description: Read and change all teams' settings, without a signed-in user.
- ID: bdd80a03-d9bc-451d-b7c4-ce7c63fe3c8f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and change teams' settings
- Description: Read and change all teams' settings, on behalf of the signed-in user.
- ID: 39d65650-9d3e-4223-80db-a335590d027e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (24)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/joinedTeams` | v1.0, beta | Application, Delegated |  | Team.ReadBasic.All (Application) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/teams` | v1.0, beta | Application, Delegated |  | Team.ReadBasic.All (Application) | Get-MgTeam, Get-MgBetaTeam |
| GET | `/teams/{id}` | v1.0, beta | Application, Delegated | Delegated | TeamSettings.Read.Group (Application) | Get-MgTeam, Get-MgBetaTeam |
| PATCH | `/teams/{id}` | v1.0, beta | Application, Delegated | Delegated | TeamSettings.ReadWrite.Group (Application) | Update-MgTeam, Update-MgBetaTeam |
| POST | `/teams/{id}/archive` | v1.0, beta | Application, Delegated | Delegated | TeamSettings.ReadWrite.Group (Application) | Invoke-MgArchiveTeam, Invoke-MgBetaArchiveTeam |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| POST | `/teams/{id}/unarchive` | v1.0, beta | Application, Delegated | Delegated | TeamSettings.ReadWrite.Group (Application) | Invoke-MgUnarchiveTeam, Invoke-MgBetaUnarchiveTeam |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/joinedTeams` | v1.0, beta | Application, Delegated |  | Team.ReadBasic.All (Application) | Get-MgUserJoinedTeam, Get-MgBetaUserJoinedTeam |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/users/{id}/teamwork/associatedTeams` | v1.0, beta | Application, Delegated |  | Team.ReadBasic.All (Application) | Get-MgUserTeamworkAssociatedTeam, Get-MgBetaUserTeamworkAssociatedTeam |

## Data it exposes

- [associatedTeamInfo](https://learn.microsoft.com/graph/api/resources/associatedteaminfo?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
