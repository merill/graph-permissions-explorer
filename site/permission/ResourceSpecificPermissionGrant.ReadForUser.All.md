# ResourceSpecificPermissionGrant.ReadForUser.All

> Allows the app to read all resource specific permissions granted on user accounts, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourceSpecificPermissionGrant.ReadForUser.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all resource specific permissions granted on user accounts
- Description: Allows the app to read all resource specific permissions granted on user accounts, without a signed-in user.
- ID: acfca4d5-f49f-40ed-9648-84068b474c73
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/permissionGrants` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
