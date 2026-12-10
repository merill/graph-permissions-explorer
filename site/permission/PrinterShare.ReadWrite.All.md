# PrinterShare.ReadWrite.All

> Allows the application to read and update printer shares on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/PrinterShare.ReadWrite.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write printer shares
- Description: Allows the application to read and update printer shares on behalf of the signed-in user. 
- ID: 06ceea37-85e2-40d7-bec3-91337a46038f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (30)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/print/recentPrinterShares` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) |  |
| GET | `/print/printers/{id}` | v1.0, beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgPrintPrinter, Get-MgBetaPrintPrinter |
| DELETE | `/print/printers/{id}/share` | beta | Delegated | Delegated |  |  |
| GET | `/print/printers/{id}/shares` | v1.0 | Delegated |  | PrinterShare.ReadBasic.All (Delegated) | Get-MgPrintPrinterShare |
| GET | `/print/printers/{id}/shares/{id}` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) | Get-MgPrintPrinterShare |
| POST | `/print/printers/{id}/shares/{id}/allowedgroups` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/print/printers/{id}/shares/{id}/allowedGroups/$ref` | v1.0 | Delegated | Delegated |  |  |
| DELETE | `/print/printershares/{id}/allowedusers/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/print/printerShares/{id}/allowedUsers/{id}/$ref` | beta | Delegated | Delegated |  |  |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/shares` | v1.0, beta | Delegated | Delegated |  | Get-MgPrintShare, Get-MgBetaPrintShare |
| POST | `/print/shares` | v1.0, beta | Delegated | Delegated |  | New-MgPrintShare, New-MgBetaPrintShare |
| GET | `/print/shares/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPrintShare, Get-MgBetaPrintShare |
| PATCH | `/print/shares/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaPrintShare, Update-MgPrintShare |
| DELETE | `/print/shares/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaPrintShare, Remove-MgPrintShare |
| POST | `/print/shares/{id}/allowedgroups` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/print/shares/{id}/allowedGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintShareAllowedGroup, Get-MgPrintShareAllowedGroup |
| DELETE | `/print/shares/{id}/allowedgroups/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/print/shares/{id}/allowedGroups/{id}/$ref` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/print/shares/{id}/allowedGroups/$ref` | beta | Delegated | Delegated |  | New-MgBetaPrintShareAllowedGroupByRef |
| POST | `/print/shares/{id}/allowedusers` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/print/shares/{id}/allowedUsers` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintShareAllowedUser, Get-MgPrintShareAllowedUser |
| DELETE | `/print/shares/{id}/allowedusers/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/print/shares/{id}/allowedUsers/{id}/$ref` | v1.0 | Delegated | Delegated |  |  |
| POST | `/print/shares/{id}/allowedUsers/$ref` | v1.0, beta | Delegated | Delegated |  | New-MgBetaPrintShareAllowedUserByRef, New-MgPrintShareAllowedUserByRef |
| GET | `/print/shares/{id}/pullPrintPrinter` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) |  |
| GET | `/users/{id}/print/recentprintershares` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) |  |

## Data it exposes

- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerShare](https://learn.microsoft.com/graph/api/resources/printershare?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
