# SecurityIdentitiesAccount.Read.All

> Allows the app to read all the identity security available identity accounts

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesAccount.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all identity security available identity accounts
- Description: Allows the app to read all the identity security available identity accounts without a signed-in user.
- ID: c5bc96f5-b4a1-4cfc-8189-d5f0d772278f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity security available identity accounts
- Description: Allows the app to read all the identity security available identity accounts
- ID: 3e9ed69a-a48e-473c-8b97-413016703a37
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/identityAccounts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentityAccount, Get-MgBetaSecurityIdentityAccount |
| GET | `/security/identities/identityAccounts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentityAccount, Get-MgBetaSecurityIdentityAccount |

## Data it exposes

- [identityAccounts](https://learn.microsoft.com/graph/api/resources/security-identityaccounts?view=graph-rest-1.0)
