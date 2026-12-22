# IdentityVerification.Read

> Allows the app to read the signed-in user's identity verification status on their behalf.

Source: https://graphpermissions.merill.net/permission/IdentityVerification.Read.html
Last changed: 2026-12-22 (new permission)
Data checked: 2026-12-22

## Permission types


### Delegated

- Display name: Read your identity verification status
- Description: Allows the app to read the signed-in user's identity verification status on their behalf.
- ID: 1a7a9f37-571e-4ae4-89f0-b7ab88b0c41c
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/identityVerificationStatus` | beta | Delegated | Delegated |  |  |
