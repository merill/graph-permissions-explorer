# SignInIdentifier.Read.All

> Allows the app to read your organization's sign-in identifiers, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SignInIdentifier.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all sign-in identifiers
- Description: Allows the app to read your organization's sign-in identifiers, without a signed-in user.
- ID: 28e1fe78-598f-4df4-b55e-18bf34218925
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read SignInIdentifiers
- Description: Allows the app to read your organization's sign-in identifiers, on behalf of the signed-in user.
- ID: 458e1edc-1e75-438c-8c7b-c32115c9d373
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/signInIdentifiers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentitySignInIdentifier |
| GET | `/identity/signInIdentifiers/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentitySignInIdentifier |

## Data it exposes

- [signInIdentifierBase](https://learn.microsoft.com/graph/api/resources/signinidentifierbase?view=graph-rest-1.0)
