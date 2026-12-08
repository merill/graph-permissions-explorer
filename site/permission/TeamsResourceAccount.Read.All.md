# TeamsResourceAccount.Read.All

> Allows the app to read your tenant's resource accounts on behalf of the signed-in admin user.

Source: https://graphpermissions.merill.net/permission/TeamsResourceAccount.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read Teams resource accounts
- Description: Allows the app to read your tenant's resource accounts without a signed-in user.
- ID: b55aa226-33a1-4396-bcf4-edce5e7a31c1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Teams resource accounts
- Description: Allows the app to read your tenant's resource accounts on behalf of the signed-in admin user.
- ID: ea2cbd09-253c-4f69-a0e6-07383c5f07cc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/teams/resourceAccounts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/teams/resourceAccounts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
