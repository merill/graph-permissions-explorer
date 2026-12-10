# ResourceSpecificPermissionGrant.ReadForUser

> Allows the app to read the resource specific permissions granted on a user account, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourceSpecificPermissionGrant.ReadForUser.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read resource specific permissions granted on a user account
- Description: Allows the app to read the resource specific permissions granted on a user account, on behalf of the signed-in user.
- ID: f1d91a8f-88e7-4774-8401-b668d5bca0c5
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/permissionGrants` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
