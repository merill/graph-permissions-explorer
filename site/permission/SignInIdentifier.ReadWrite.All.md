# SignInIdentifier.ReadWrite.All

> Allows the app to read and write your organization's sign-in identifiers, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SignInIdentifier.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all sign-in identifiers
- Description: Allows the app to read and write your organization's sign-in identifiers, without a signed-in user.
- ID: 7fc588a2-ea2d-4d1f-bcf7-33c324b149b8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all sign-in identifiers
- Description: Allows the app to read and write your organization's sign-in identifiers, on behalf of the signed-in user.
- ID: b4673c3c-7b5a-4012-9826-7c7e3c8db6af
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/signInIdentifiers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentitySignInIdentifier |
| POST | `/identity/signInIdentifiers` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentitySignInIdentifier |
| GET | `/identity/signInIdentifiers/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentitySignInIdentifier |
| PATCH | `/identity/signInIdentifiers/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentitySignInIdentifier |
| DELETE | `/identity/signInIdentifiers/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentitySignInIdentifier |

## Data it exposes

- [customUsernameSignInIdentifier](https://learn.microsoft.com/graph/api/resources/customusernamesigninidentifier?view=graph-rest-1.0)
- [signInIdentifierBase](https://learn.microsoft.com/graph/api/resources/signinidentifierbase?view=graph-rest-1.0)
