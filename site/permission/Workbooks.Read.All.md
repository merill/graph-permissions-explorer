# Workbooks.Read.All

> Allows the app to read all workbooks on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Workbooks.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all workbooks
- Description: Allows the app to read all workbooks without a signed-in user.
- ID: d6559210-2a3e-46f8-90b3-e69ef5507772
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all workbooks
- Description: Allows the app to read all workbooks on behalf of the signed-in user.
- ID: e37141d2-4e2c-459d-8e5b-5214ae4af482
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/workbooks` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityWorkbook |
| GET | `/security/workbooks/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityWorkbook |

## Data it exposes

- [workbook](https://learn.microsoft.com/graph/api/resources/security-workbook?view=graph-rest-1.0)
