# IdentityVerification.ReadWrite.All

> Allows the app to read and update identity verification status and verification events for users in your organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityVerification.ReadWrite.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read and write identity verification status
- Description: Allows the app to read and update identity verification status and verification events for all users in your organization without a signed-in user.
- ID: f8156ad0-2dfb-423c-80bc-1faa9e353464
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write identity verification status
- Description: Allows the app to read and update identity verification status and verification events for users in your organization on behalf of the signed-in user.
- ID: b5200931-a7d5-49f6-a10a-0e1308ad01d2
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/identityVerificationStatus` | beta | Application, Delegated |  | IdentityVerification.Read.All (Application), IdentityVerification.Read (Delegated) |  |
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
