# SecurityIdentitiesHealth.Read.All

> Allows the app to read all the identity security health issues of signed user

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesHealth.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all identity security health issues
- Description: Allows the app to read all the identity security health issues without a signed-in user.
- ID: f8dcd971-5d83-4e1e-aa95-ef44611ad351
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity security health issues
- Description: Allows the app to read all the identity security health issues of signed user
- ID: a0d0da43-a6df-4416-b63d-99c79991aae8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/healthIssues` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentityHealthIssue, Get-MgBetaSecurityIdentityHealthIssue |
| GET | `/security/identities/healthIssues/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIdentityHealthIssue, Get-MgBetaSecurityIdentityHealthIssue |

## Data it exposes

- [healthIssue](https://learn.microsoft.com/graph/api/resources/security-healthissue?view=graph-rest-1.0)
