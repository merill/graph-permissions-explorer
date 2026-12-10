# UserAuthMethod-ResourceKey.ReadWrite.All

> Allows the app to read and delete the keys associated with the user representing a resource account.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-ResourceKey.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and delete all users' external authentication methods
- Description: Allows the app to read and delete the keys associated with the user representing a resource account.
- ID: 1bf7461f-222a-4525-9760-f7739228d0f4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and delete the keys associated with the user representing a resource account.
- Description: Allows the app to read and delete the keys associated with the user representing a resource account.
- ID: e71dec0d-02b4-429d-a49a-030950d45faa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) | Get-MgUserAuthenticationResourceAccountKeyAuthenticationMethod, Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) | Get-MgUserAuthenticationResourceAccountKeyAuthenticationMethod, Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| DELETE | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationResourceAccountKeyAuthenticationMethod, Remove-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourcekeyauthenticationmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) |  |
| GET | `/users/{id}/authentication/resourcekeyauthenticationmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) |  |
| DELETE | `/users/{id}/authentication/resourcekeyauthenticationmethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [resourceAccountKeyAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/resourceaccountkeyauthenticationmethod?view=graph-rest-1.0)
