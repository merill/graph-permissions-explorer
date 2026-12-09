# EngagementRole.Read.All

> Allows the app to list all Viva Engage roles and role memberships on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EngagementRole.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all Viva Engage roles and role memberships
- Description: Allows the app to list all Viva Engage roles and role memberships without a signed-in user.
- ID: 30614864-4114-45ef-bdd9-0dd7894a1cc4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Viva Engage roles and role memberships
- Description: Allows the app to list all Viva Engage roles and role memberships on behalf of the signed-in user.
- ID: 3cad91a5-8413-4c4a-acfe-dfeb83d1366d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/roles` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeExperience/roles/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/employeeExperience/assignedRoles` | v1.0, beta | Application | Application |  |  |
| GET | `/user/{id}/employeeExperience/assignedRoles` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/employeeExperience/assignedRoles` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [engagementRole](https://learn.microsoft.com/graph/api/resources/engagementrole?view=graph-rest-1.0)
- [engagementRoleMember](https://learn.microsoft.com/graph/api/resources/engagementrolemember?view=graph-rest-1.0)
