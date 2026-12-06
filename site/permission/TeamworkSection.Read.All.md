# TeamworkSection.Read.All

> Allows the app to read all users' sections (folders) for organizing chats and channels in Teams, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkSection.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all users' sections
- Description: Allows the app to read all users' sections (folders) for organizing chats and channels in Teams, without a signed-in user.
- ID: e9e1b87a-726e-4628-8fab-d1fc58d4d9ad
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/teamwork/sections` | beta | Application | Application |  | Get-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}` | beta | Application | Application |  | Get-MgBetaUserTeamworkSection |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents` | beta | Application | Application |  |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}` | beta | Application | Application |  |  |
| GET | `/users/{id}/teamwork/sections/{id}/hostedContents/{id}/$value` | beta | Application | Application |  |  |
| GET | `/users/{id}/teamwork/sections/{id}/items` | beta | Application | Application |  | Get-MgBetaUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/{id}/items/{id}` | beta | Application | Application |  | Get-MgBetaUserTeamworkSectionItem |
| GET | `/users/{id}/teamwork/sections/delta` | beta | Application | Application |  |  |

## Data it exposes

- [teamworkSection](https://learn.microsoft.com/graph/api/resources/teamworksection?view=graph-rest-1.0)
- [teamworkSectionItem](https://learn.microsoft.com/graph/api/resources/teamworksectionitem?view=graph-rest-1.0)
- [userTeamwork](https://learn.microsoft.com/graph/api/resources/userteamwork?view=graph-rest-1.0)
