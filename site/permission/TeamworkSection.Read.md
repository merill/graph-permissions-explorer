# TeamworkSection.Read

> Allows the app to read the signed-in user's sections (folders) for organizing chats and channels in Teams.

Source: https://graphpermissions.merill.net/permission/TeamworkSection.Read.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read your sections
- Description: Allows the app to read the signed-in user's sections (folders) for organizing chats and channels in Teams.
- ID: 87a3258d-8c34-49e2-ab91-9b8bdbd79177
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/teamwork/sections` | beta | Delegated | Delegated |  | Get-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}/$value` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/teamwork/sections/{id}/items` | beta | Delegated | Delegated |  | Get-MgBetaUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/{id}/items/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/delta` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [teamworkSection](https://learn.microsoft.com/graph/api/resources/teamworksection?view=graph-rest-1.0)
- [teamworkSectionItem](https://learn.microsoft.com/graph/api/resources/teamworksectionitem?view=graph-rest-1.0)
- [userTeamwork](https://learn.microsoft.com/graph/api/resources/userteamwork?view=graph-rest-1.0)
