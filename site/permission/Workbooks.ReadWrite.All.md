# Workbooks.ReadWrite.All

> Allows the app to read and write all workbooks on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Workbooks.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all workbooks
- Description: Allows the app to read and write all workbooks without a signed-in user.
- ID: 164a9e2c-8434-444a-a250-b8c70dded2af
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write all workbooks
- Description: Allows the app to read and write all workbooks on behalf of the signed-in user.
- ID: 5cf5c2d4-f542-4e67-b524-51ab19ef7584
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/workbooks` | beta | Application, Delegated |  | Workbooks.Read.All (Application) | Get-MgBetaSecurityWorkbook |
| POST | `/security/workbooks` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityWorkbook |
| GET | `/security/workbooks/{id}` | beta | Application, Delegated |  | Workbooks.Read.All (Application) | Get-MgBetaSecurityWorkbook |
| PATCH | `/security/workbooks/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityWorkbook |
| DELETE | `/security/workbooks/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityWorkbook |

## Data it exposes

- [workbook](https://learn.microsoft.com/graph/api/resources/security-workbook?view=graph-rest-1.0)
- [workbookContent](https://learn.microsoft.com/graph/api/resources/security-workbookcontent?view=graph-rest-1.0)
