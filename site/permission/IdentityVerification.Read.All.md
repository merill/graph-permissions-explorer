# IdentityVerification.Read.All

> Allows the app to read identity verification status and verification events for users in your organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityVerification.Read.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read identity verification status
- Description: Allows the app to read identity verification status and verification events for all users in your organization without a signed-in user.
- ID: 7a49f33e-03b5-4057-8880-d584615272b4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity verification status
- Description: Allows the app to read identity verification status and verification events for users in your organization on behalf of the signed-in user.
- ID: 4e60629d-9e61-4231-bad2-65a4ca5c916b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/identityVerificationStatus` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/identityVerificationStatus` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [identityVerificationStatus](https://learn.microsoft.com/graph/api/resources/identityverificationstatus?view=graph-rest-1.0)
