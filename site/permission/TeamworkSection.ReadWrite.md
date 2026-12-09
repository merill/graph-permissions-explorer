# TeamworkSection.ReadWrite

> Allows the app to read and write the signed-in user's sections (folders) for organizing chats and channels in Teams.

Source: https://graphpermissions.merill.net/permission/TeamworkSection.ReadWrite.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read and write your sections
- Description: Allows the app to read and write the signed-in user's sections (folders) for organizing chats and channels in Teams.
- ID: 70dbe5e8-39b9-40f3-8c65-3ec7b00ad804
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/teamwork/sections/{id}/items/reorder` | beta | Delegated | Delegated |  | Invoke-MgBetaReorderUserTeamworkSectionItem |
| POST | `/me/teamwork/sections/reorder` | beta | Delegated | Delegated |  | Invoke-MgBetaReorderUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections` | beta | Delegated |  | TeamworkSection.Read (Delegated) | Get-MgBetaUserTeamworkSection |
| POST | `/users/{id}/teamwork/sections` | beta | Delegated | Delegated |  | New-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}` | beta | Delegated |  | TeamworkSection.Read (Delegated) | Get-MgBetaUserTeamworkSection |
| PATCH | `/users/{id}/teamwork/sections/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserTeamworkSection |
| DELETE | `/users/{id}/teamwork/sections/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents` | beta | Delegated |  | TeamworkSection.Read (Delegated) |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}` | beta | Delegated |  | TeamworkSection.Read (Delegated) |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}/$value` | beta | Delegated |  | TeamworkSection.Read (Delegated) |  |
| GET | `/users/{id}/teamwork/sections/{id}/items` | beta | Delegated |  | TeamworkSection.Read (Delegated) | Get-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items` | beta | Delegated | Delegated |  | New-MgBetaUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/{id}/items/{id}` | beta | Delegated |  | TeamworkSection.Read (Delegated) | Get-MgBetaUserTeamworkSectionItem |
| DELETE | `/users/{id}/teamwork/sections/{id}/items/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items/{id}/move` | beta | Delegated | Delegated |  | Move-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items/reorder` | beta | Delegated | Delegated |  | Invoke-MgBetaReorderUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/delta` | beta | Delegated |  | TeamworkSection.Read (Delegated) |  |
| POST | `/users/{id}/teamwork/sections/reorder` | beta | Delegated | Delegated |  | Invoke-MgBetaReorderUserTeamworkSection |

## Data it exposes

- [sectionDisplayIcon](https://learn.microsoft.com/graph/api/resources/sectiondisplayicon?view=graph-rest-1.0)
- [teamworkSection](https://learn.microsoft.com/graph/api/resources/teamworksection?view=graph-rest-1.0)
- [teamworkSectionItem](https://learn.microsoft.com/graph/api/resources/teamworksectionitem?view=graph-rest-1.0)
- [userTeamwork](https://learn.microsoft.com/graph/api/resources/userteamwork?view=graph-rest-1.0)
