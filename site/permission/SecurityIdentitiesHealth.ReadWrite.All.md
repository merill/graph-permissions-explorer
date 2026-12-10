# SecurityIdentitiesHealth.ReadWrite.All

> Allows the app to read and write identity security health issues on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesHealth.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all identity security health issues
- Description: Allows the app to read and write identity security health issues without a signed-in user.
- ID: ab03ddd5-7ae4-4f2e-8af8-86654f7e0a27
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write identity security health issues
- Description: Allows the app to read and write identity security health issues on behalf of the signed-in user.
- ID: 53e51eec-2d9b-4990-97f3-c9aa5d5652c3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/healthIssues` | v1.0, beta | Application, Delegated |  | SecurityIdentitiesHealth.Read.All (Application) | Get-MgSecurityIdentityHealthIssue, Get-MgBetaSecurityIdentityHealthIssue |
| GET | `/security/identities/healthIssues/{id}` | v1.0, beta | Application, Delegated |  | SecurityIdentitiesHealth.Read.All (Application) | Get-MgSecurityIdentityHealthIssue, Get-MgBetaSecurityIdentityHealthIssue |
| PATCH | `/security/identities/healthIssues/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityIdentityHealthIssue, Update-MgBetaSecurityIdentityHealthIssue |

## Data it exposes

- [healthIssue](https://learn.microsoft.com/graph/api/resources/security-healthissue?view=graph-rest-1.0)
