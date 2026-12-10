# EngagementRole.Read

> Allows the app to list a user's Viva Engage roles, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EngagementRole.Read.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read a user's Viva Engage roles 
- Description: Allows the app to list a user's Viva Engage roles, on behalf of the signed-in user.
- ID: 9f1da0fc-345c-4dfb-bab5-5215a073a417
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/employeeExperience/assignedRoles` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/employeeExperience/assignedRoles` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [engagementRole](https://learn.microsoft.com/graph/api/resources/engagementrole?view=graph-rest-1.0)
