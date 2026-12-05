# User.ReadWrite.CrossCloud

> Allows the app to read and update external cloud user profiles without a signed in user.

Source: https://graphpermissions.merill.net/permission/User.ReadWrite.CrossCloud.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write profiles of users that originate from an external cloud.
- Description: Allows the app to read and update external cloud user profiles without a signed in user.
- ID: 5652f862-b626-407b-a3e6-248aeb95763c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application |  |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| GET | `/users` | v1.0, beta | Application |  | User.Read.All (Application) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0, beta | Application |  | User.Read.All (Application) | Get-MgUser, Get-MgBetaUser |
| PATCH | `/users/{id}` | v1.0, beta | Application |  | User-Mail.ReadWrite.All (Application) | Update-MgUser, Update-MgBetaUser |
| DELETE | `/users/{id}` | v1.0, beta | Application |  |  | Remove-MgUser, Remove-MgBetaUser |
| GET | `/users/{id}/photo` | v1.0, beta | Application |  |  | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application |  | User.ReadBasic.All (Application) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
