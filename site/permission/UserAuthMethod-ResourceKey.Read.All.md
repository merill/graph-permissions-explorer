# UserAuthMethod-ResourceKey.Read.All

> Allows the app to read the keys associated with the user representing a resource account.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-ResourceKey.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all users' external authentication methods
- Description: Allows the app to read the keys associated with the user representing a resource account.
- ID: 94ed018c-a499-47e0-beef-803b93873ece
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read the keys associated with the user representing a resource account.
- Description: Allows the app to read the keys associated with the user representing a resource account.
- ID: c86e40fc-66fd-4d68-802e-b90e3038f5e8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationResourceAccountKeyAuthenticationMethod, Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationResourceAccountKeyAuthenticationMethod, Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourcekeyauthenticationmethods` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/authentication/resourcekeyauthenticationmethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [resourceAccountKeyAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/resourceaccountkeyauthenticationmethod?view=graph-rest-1.0)
