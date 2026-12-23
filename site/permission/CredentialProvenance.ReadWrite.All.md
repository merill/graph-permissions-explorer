# CredentialProvenance.ReadWrite.All

> Allows the app to read and write identity-verification provenance (Chain of Trust) on user credentials on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CredentialProvenance.ReadWrite.All.html
Data checked: 2026-12-23

## Permission types

### Application

- Display name: Read and write all credential provenance
- Description: Allows the app to read and write identity-verification provenance (Chain of Trust) on user credentials without a signed-in user.
- ID: 5b1d22d5-cbeb-445b-9131-ed913637fc52
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write credential provenance
- Description: Allows the app to read and write identity-verification provenance (Chain of Trust) on user credentials on behalf of the signed-in user.
- ID: ac2b85ca-15ec-4c9e-8394-dcef92d78a5d
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/users/{id}/authentication/methods/{id}/attestProvenance` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/authentication/provenance` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [authenticationMethod](https://learn.microsoft.com/graph/api/resources/authenticationmethod?view=graph-rest-1.0)
- [credentialProvenance](https://learn.microsoft.com/graph/api/resources/credentialprovenance?view=graph-rest-1.0)
- [identityVerificationEvent](https://learn.microsoft.com/graph/api/resources/identityverificationevent?view=graph-rest-1.0)
