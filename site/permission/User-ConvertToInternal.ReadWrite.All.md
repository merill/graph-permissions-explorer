# User-ConvertToInternal.ReadWrite.All

> Allow the app to convert an external user to an internal member user, on behalf of signed-in user.

Source: https://graphpermissions.merill.net/permission/User-ConvertToInternal.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Convert an external user to internal member user
- Description: Allow the app to convert an external user to an internal member user, without a signed-in user.
- ID: 9d952b72-f741-4b40-9185-8c53076c2339
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Convert an external user to internal memeber user
- Description: Allow the app to convert an external user to an internal member user, on behalf of signed-in user.
- ID: 550e695c-7511-40f4-ac79-e8fb9c82552d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/users/{id}/convertExternalToInternalMemberUser` | beta | Application, Delegated | Application, Delegated |  | Convert-MgBetaUserExternalToInternalMemberUser |

## Data it exposes

- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
