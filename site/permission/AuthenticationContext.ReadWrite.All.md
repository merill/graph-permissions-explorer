# AuthenticationContext.ReadWrite.All

> Allows the app to read and update all authentication context information in your organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AuthenticationContext.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all authentication context information
- Description: Allows the app to read and update the authentication context information in your organization without a signed-in user.
- ID: a88eef72-fed0-4bf7-a2a9-f19df33f8b83
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all authentication context information
- Description: Allows the app to read and update all authentication context information in your organization on behalf of the signed-in user.
- ID: ba6d575a-1344-4516-b777-1404f5593057
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/conditionalAccess/authenticationContextClassReferences` | v1.0, beta | Application, Delegated |  | AuthenticationContext.Read.All (Application) | Get-MgIdentityConditionalAccessAuthenticationContextClassReference, Get-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| POST | `/identity/conditionalAccess/authenticationContextClassReferences` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| PUT | `/identity/conditionalaccess/authenticationcontextclassreferences/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/authenticationContextClassReferences/{id}` | v1.0, beta | Application, Delegated |  | AuthenticationContext.Read.All (Application) | Get-MgIdentityConditionalAccessAuthenticationContextClassReference, Get-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| PATCH | `/identity/conditionalAccess/authenticationContextClassReferences/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityConditionalAccessAuthenticationContextClassReference, Update-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| DELETE | `/identity/conditionalAccess/authenticationContextClassReferences/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityConditionalAccessAuthenticationContextClassReference, Remove-MgIdentityConditionalAccessAuthenticationContextClassReference |

## Data it exposes

- [authenticationContextClassReference](https://learn.microsoft.com/graph/api/resources/authenticationcontextclassreference?view=graph-rest-1.0)
