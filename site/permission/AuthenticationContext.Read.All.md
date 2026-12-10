# AuthenticationContext.Read.All

> Allows the app to read all authentication context information in your organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AuthenticationContext.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all authentication context information
- Description: Allows the app to read the authentication context information in your organization without a signed-in user.
- ID: 381f742f-e1f8-4309-b4ab-e3d91ae4c5c1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all authentication context information
- Description: Allows the app to read all authentication context information in your organization on behalf of the signed-in user.
- ID: 57b030f1-8c35-469c-b0d9-e4a077debe70
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/conditionalAccess/authenticationContextClassReferences` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessAuthenticationContextClassReference, Get-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| GET | `/identity/conditionalAccess/authenticationContextClassReferences/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityConditionalAccessAuthenticationContextClassReference, Get-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |

## Data it exposes

- [authenticationContextClassReference](https://learn.microsoft.com/graph/api/resources/authenticationcontextclassreference?view=graph-rest-1.0)
