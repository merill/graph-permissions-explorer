# User.ReadUpdate.All

> Allows the app to read and update users, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User.ReadUpdate.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and update users
- Description: Allows the app to read and update users, without a signed-in user.
- ID: 5639c449-cfd9-4088-bc48-3e16da108bf8
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and update users
- Description: Allows the app to read and update users, on behalf of the signed-in user.
- ID: f8b099f1-a6ce-4e00-8fff-5f783ff4faeb
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/me` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUser, Update-MgBetaUser |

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
