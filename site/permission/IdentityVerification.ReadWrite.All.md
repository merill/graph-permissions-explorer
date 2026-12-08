# IdentityVerification.ReadWrite.All

> 

Source: https://graphpermissions.merill.net/permission/IdentityVerification.ReadWrite.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-08

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 4 (Critical)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/identityVerificationStatus` | beta | Application, Delegated |  | IdentityVerification.Read.All (Application) |  |
| GET | `/users/{id}/identityVerificationStatus` | beta | Application, Delegated |  | IdentityVerification.Read.All (Application) |  |
| POST | `/users/{id}/identityVerificationStatus/verificationEvents` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/identityVerificationStatus/verificationEvents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/identityVerificationStatus/verificationEvents/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/identityVerificationStatus/verificationEvents/{id}/block` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/identityVerificationStatus/verificationEvents/{id}/unblock` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [identityVerificationEvent](https://learn.microsoft.com/graph/api/resources/identityverificationevent?view=graph-rest-1.0)
- [identityVerificationStatus](https://learn.microsoft.com/graph/api/resources/identityverificationstatus?view=graph-rest-1.0)
- [verificationEventDetail](https://learn.microsoft.com/graph/api/resources/verificationeventdetail?view=graph-rest-1.0)
- [verificationEventLifecycle](https://learn.microsoft.com/graph/api/resources/verificationeventlifecycle?view=graph-rest-1.0)
- [verificationEventOverride](https://learn.microsoft.com/graph/api/resources/verificationeventoverride?view=graph-rest-1.0)
