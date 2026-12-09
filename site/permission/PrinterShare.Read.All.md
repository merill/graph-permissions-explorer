# PrinterShare.Read.All

> Allows the application to read printer shares on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/PrinterShare.Read.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read printer shares
- Description: Allows the application to read printer shares on behalf of the signed-in user. 
- ID: ed11134d-2f3f-440d-a2e1-411efada2502
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/print/recentPrinterShares` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) |  |
| GET | `/print/printers/{id}` | v1.0, beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgPrintPrinter, Get-MgBetaPrintPrinter |
| GET | `/print/printers/{id}/shares` | v1.0 | Delegated |  | PrinterShare.ReadBasic.All (Delegated) | Get-MgPrintPrinterShare |
| GET | `/print/printers/{id}/shares/{id}` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) | Get-MgPrintPrinterShare |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/shares` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) | Get-MgPrintShare, Get-MgBetaPrintShare |
| GET | `/print/shares/{id}` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) | Get-MgPrintShare, Get-MgBetaPrintShare |
| GET | `/print/shares/{id}/allowedGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintShareAllowedGroup, Get-MgPrintShareAllowedGroup |
| GET | `/print/shares/{id}/allowedUsers` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintShareAllowedUser, Get-MgPrintShareAllowedUser |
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
