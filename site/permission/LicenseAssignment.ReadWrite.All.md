# LicenseAssignment.ReadWrite.All

> Allows an app to manage license assignments for users and groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LicenseAssignment.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Manage all license assignments
- Description: Allows an app to manage license assignments for users and groups, without a signed-in user.
- ID: 5facf0c1-8979-4e95-abcf-ff3d079771c0
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Manage all license assignments
- Description: Allows an app to manage license assignments for users and groups, on behalf of the signed-in user.
- ID: f55016cc-149c-447e-8f21-7cf3ec1d6350
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/groups/{id}/assignLicense` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgGroupLicense, Set-MgBetaGroupLicense |
| POST | `/users/{id}/assignLicense` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserLicense, Set-MgBetaUserLicense |

## Data it exposes

- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [subscribedSku](https://learn.microsoft.com/graph/api/resources/subscribedsku?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
