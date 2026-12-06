# TeamworkSection.ReadWrite.All

> Allows the app to read and write all users' sections (folders) for organizing chats and channels in Teams, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkSection.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all users' sections
- Description: Allows the app to read and write all users' sections (folders) for organizing chats and channels in Teams, without a signed-in user.
- ID: fd99f9da-42d6-4d00-8a41-4161bea42309
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/teamwork/sections/{id}/items/reorder` | beta | Application | Application |  | Invoke-MgBetaReorderUserTeamworkSectionItem |
| POST | `/me/teamwork/sections/reorder` | beta | Application | Application |  | Invoke-MgBetaReorderUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections` | beta | Application |  | TeamworkSection.Read.All (Application) | Get-MgBetaUserTeamworkSection |
| POST | `/users/{id}/teamwork/sections` | beta | Application | Application |  | New-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}` | beta | Application |  | TeamworkSection.Read.All (Application) | Get-MgBetaUserTeamworkSection |
| PATCH | `/users/{id}/teamwork/sections/{id}` | beta | Application | Application |  | Update-MgBetaUserTeamworkSection |
| DELETE | `/users/{id}/teamwork/sections/{id}` | beta | Application | Application |  | Remove-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents` | beta | Application |  | TeamworkSection.Read.All (Application) |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}` | beta | Application |  | TeamworkSection.Read.All (Application) |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}/$value` | beta | Application |  | TeamworkSection.Read.All (Application) |  |
| GET | `/users/{id}/teamwork/sections/{id}/items` | beta | Application |  | TeamworkSection.Read.All (Application) | Get-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items` | beta | Application | Application |  | New-MgBetaUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/{id}/items/{id}` | beta | Application |  | TeamworkSection.Read.All (Application) | Get-MgBetaUserTeamworkSectionItem |
| DELETE | `/users/{id}/teamwork/sections/{id}/items/{id}` | beta | Application | Application |  | Remove-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items/{id}/move` | beta | Application | Application |  | Move-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items/reorder` | beta | Application | Application |  | Invoke-MgBetaReorderUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/delta` | beta | Application |  | TeamworkSection.Read.All (Application) |  |
| POST | `/users/{id}/teamwork/sections/reorder` | beta | Application | Application |  | Invoke-MgBetaReorderUserTeamworkSection |

## Data it exposes

- [sectionDisplayIcon](https://learn.microsoft.com/graph/api/resources/sectiondisplayicon?view=graph-rest-1.0)
- [teamworkSection](https://learn.microsoft.com/graph/api/resources/teamworksection?view=graph-rest-1.0)
- [teamworkSectionItem](https://learn.microsoft.com/graph/api/resources/teamworksectionitem?view=graph-rest-1.0)
- [userTeamwork](https://learn.microsoft.com/graph/api/resources/userteamwork?view=graph-rest-1.0)
