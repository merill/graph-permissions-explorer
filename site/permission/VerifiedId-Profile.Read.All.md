# VerifiedId-Profile.Read.All

> This role can read Verified Id profiles in a tenant.

Source: https://graphpermissions.merill.net/permission/VerifiedId-Profile.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Verified Id profiles
- Description: This role can read Verified Id profiles in a tenant.
- ID: e227c591-dd64-4a8a-a033-816167f7c938
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Verified Id profiles
- Description: This role can read Verified Id profiles in a tenant.
- ID: 604b2056-41ed-4c56-aad5-1241d4ef7333
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/verifiedId/profiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityVerifiedIdProfile, Get-MgBetaIdentityVerifiedIdProfile |
| GET | `/identity/verifiedId/profiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityVerifiedIdProfile, Get-MgBetaIdentityVerifiedIdProfile |

## Data it exposes

- [verifiedIdProfile](https://learn.microsoft.com/graph/api/resources/verifiedidprofile?view=graph-rest-1.0)
