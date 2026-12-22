# User-PasswordProfile.ReadWrite.All

> Allows the app to read and write password profiles and reset passwords for all users, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User-PasswordProfile.ReadWrite.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read and write all password profiles and reset user passwords
- Description: Allows the app to read and write password profiles and reset passwords for all users, without a signed-in user.
- ID: cc117bb9-00cf-4eb8-b580-ea2a878fe8f7
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write password profiles and reset user passwords
- Description: Allows the app to read and write password profiles and reset passwords for all users, on behalf of the signed-in user.
- ID: 56760768-b641-451f-8906-e1b8ab31bca7
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUser, Get-MgBetaUser |
| PATCH | `/me` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUser, Update-MgBetaUser |
| POST | `/me/changePassword` | v1.0, beta | Delegated | Delegated |  | Update-MgUserPassword, Update-MgBetaUserPassword |
| GET | `/users` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgUser |
| PATCH | `/users/{id}` | v1.0, beta | Application, Delegated |  | User.ReadWrite.All (Application) | Update-MgUser, Update-MgBetaUser |
| PATCH | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [objectIdentity](https://learn.microsoft.com/graph/api/resources/objectidentity?view=graph-rest-1.0)
- [onPremisesExtensionAttributes](https://learn.microsoft.com/graph/api/resources/onpremisesextensionattributes?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
