# EngagementRole.ReadWrite.All

> Allows the app to assign Viva Engage role to a user, and remove a Viva Engage role from a user behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EngagementRole.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Modify Viva Engage role membership
- Description: Allows the app to assign Viva Engage role to a user, and remove a Viva Engage role from a user without a signed-in user.
- ID: 3ede5358-7366-4da8-a2f7-472bf9c7cc34
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Modify Viva Engage role membership
- Description: Allows the app to assign Viva Engage role to a user, and remove a Viva Engage role from a user behalf of the signed-in user.
- ID: 4905982d-6459-4ccd-949c-949fefc0a8f2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/roles` | v1.0, beta | Application, Delegated |  | EngagementRole.Read.All (Application) |  |
| GET | `/employeeExperience/roles/{id}/members` | v1.0, beta | Application, Delegated |  | EngagementRole.Read.All (Application) |  |
| POST | `/employeeExperience/roles/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/employeeExperience/roles/{id}/members/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/employeeExperience/assignedRoles` | v1.0, beta | Application, Delegated |  | EngagementRole.Read.All (Application), EngagementRole.Read (Delegated) |  |
| GET | `/user/{id}/employeeExperience/assignedRoles` | beta | Application, Delegated |  | EngagementRole.Read.All (Application) |  |
| GET | `/users/{id}/employeeExperience/assignedRoles` | v1.0, beta | Application, Delegated |  | EngagementRole.Read.All (Application), EngagementRole.Read (Delegated) |  |

## Data it exposes

- [engagementRole](https://learn.microsoft.com/graph/api/resources/engagementrole?view=graph-rest-1.0)
- [engagementRoleMember](https://learn.microsoft.com/graph/api/resources/engagementrolemember?view=graph-rest-1.0)
