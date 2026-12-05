# IdentityVerification.Read.All

> 

Source: https://graphpermissions.merill.net/permission/IdentityVerification.Read.All.html
Data checked: 2026-12-05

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

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/identityVerificationStatus` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [identityVerificationStatus](https://learn.microsoft.com/graph/api/resources/identityverificationstatus?view=graph-rest-1.0)
