# IdentityVerification.Read.All

> 

Source: https://graphpermissions.merill.net/permission/IdentityVerification.Read.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/identityVerificationStatus` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/identityVerificationStatus` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [identityVerificationStatus](https://learn.microsoft.com/graph/api/resources/identityverificationstatus?view=graph-rest-1.0)
