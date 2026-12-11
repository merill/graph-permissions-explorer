# CredentialProvenance.ReadWrite.All

> 

Source: https://graphpermissions.merill.net/permission/CredentialProvenance.ReadWrite.All.html
Data checked: 2026-12-11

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
