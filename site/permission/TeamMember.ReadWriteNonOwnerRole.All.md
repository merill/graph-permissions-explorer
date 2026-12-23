# TeamMember.ReadWriteNonOwnerRole.All

> Add and remove members from all teams, on behalf of the signed-in user. Does not allow adding or removing a member with the owner role. Additionally, does not allow the app to elevate an existing member to the owner role.

Source: https://graphpermissions.merill.net/permission/TeamMember.ReadWriteNonOwnerRole.All.html
Last changed: 2026-12-21 (2 APIs added)
Data checked: 2026-12-23

## Permission types

### Application

- Display name: Add and remove members with non-owner role for all teams
- Description: Add and remove members from all teams, without a signed-in user. Does not allow adding or removing a member with the owner role. Additionally, does not allow the app to elevate an existing member to the owner role.
- ID: 4437522e-9a86-4a41-a7da-e380edd4a97d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Add and remove members with non-owner role for all teams
- Description: Add and remove members from all teams, on behalf of the signed-in user. Does not allow adding or removing a member with the owner role. Additionally, does not allow the app to elevate an existing member to the owner role.
- ID: 2104a4db-3a2f-4ea0-9dba-143d457dc666
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/teams/{id}/channels/{id}/members/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/teams/{id}/joinRequests` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/joinRequests/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/teams/{id}/joinRequests/approve` | beta | Delegated | Delegated |  |  |
| POST | `/teams/{id}/joinRequests/reject` | beta | Delegated | Delegated |  |  |
| POST | `/teams/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTeamMember, New-MgBetaTeamMember |
| PATCH | `/teams/{id}/members/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaTeamMember, Update-MgTeamMember |
| DELETE | `/teams/{id}/members/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTeamMember, Remove-MgBetaTeamMember |
| POST | `/teams/{id}/members/add` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgTeamMember, Add-MgBetaTeamMember |

## Data it exposes

- [actionResultPart](https://learn.microsoft.com/graph/api/resources/actionresultpart?view=graph-rest-1.0)
- [change-notifications-api-overview](https://learn.microsoft.com/graph/api/resources/change-notifications-api-overview?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamJoinRequest](https://learn.microsoft.com/graph/api/resources/teamjoinrequest?view=graph-rest-1.0)
- [teamJoinRequestActionResult](https://learn.microsoft.com/graph/api/resources/teamjoinrequestactionresult?view=graph-rest-1.0)
