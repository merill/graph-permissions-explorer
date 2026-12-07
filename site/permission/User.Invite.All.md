# User.Invite.All

> Allows the app to invite guest users to the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User.Invite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Invite guest users to the organization
- Description: Allows the app to invite guest users to the organization, without a signed-in user.
- ID: 09850681-111b-4a89-9bed-3f2cae46d706
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Invite guest users to the organization
- Description: Allows the app to invite guest users to the organization, on behalf of the signed-in user.
- ID: 63dd7cd9-b489-4adf-a28c-ac38b9a0f962
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/invitations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgInvitation, New-MgBetaInvitation |

## Data it exposes

- [invitation](https://learn.microsoft.com/graph/api/resources/invitation?view=graph-rest-1.0)
- [invitedUserMessageInfo](https://learn.microsoft.com/graph/api/resources/invitedusermessageinfo?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
