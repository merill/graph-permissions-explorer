# User-LifeCycleInfo.ReadWrite.All

> Allows the app to read and write the lifecycle information like employeeLeaveDateTime of users in your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User-LifeCycleInfo.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all users' lifecycle information
- Description: Allows the app to read and write the lifecycle information like employeeLeaveDateTime of users in your organization, without a signed-in user.
- ID: 925f1248-0f97-47b9-8ec8-538c54e01325
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write all users' lifecycle information
- Description: Allows the app to read and write the lifecycle information like employeeLeaveDateTime of users in your organization, on behalf of the signed-in user.
- ID: 7ee7473e-bd4b-4c9f-987c-bd58481f5fa2
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/me` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application), User.ReadWrite (Delegated) | Update-MgUser, Update-MgBetaUser |
| PATCH | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application) |  |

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
