# Storyline.Read.All

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/Storyline.Read.All.html
Data checked: 2026-12-21

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/employeeExperience/storyline/followers` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/employeeExperience/storyline/followings` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [storyline](https://learn.microsoft.com/graph/api/resources/storyline?view=graph-rest-1.0)
- [storylineFollower](https://learn.microsoft.com/graph/api/resources/storylinefollower?view=graph-rest-1.0)
- [storylineFollowing](https://learn.microsoft.com/graph/api/resources/storylinefollowing?view=graph-rest-1.0)
