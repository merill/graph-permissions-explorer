# User.Create

> Allows the app to create users, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User.Create.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Create users
- Description: Allows the app to create users, without a signed-in user.
- ID: 4240f680-4f73-4082-a766-aa916a2dc9b3
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Create users
- Description: Allows the app to create users, on behalf of the signed-in user.
- ID: d8ce6a2a-46ff-438e-96bc-020f23870a55
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/users` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUser, New-MgBetaUser |

## Data it exposes

- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [objectIdentity](https://learn.microsoft.com/graph/api/resources/objectidentity?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
