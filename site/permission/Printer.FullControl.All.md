# Printer.FullControl.All

> Allows the application to create (register), read, update, and delete (unregister) printers on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/Printer.FullControl.All.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Register, read, update, and unregister printers
- Description: Allows the application to create (register), read, update, and delete (unregister) printers on behalf of the signed-in user. 
- ID: 93dae4bd-43a1-4a23-9a1a-92957e1d9121
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/operations/{id}` | v1.0, beta | Delegated |  | Printer.Create (Delegated) | Get-MgBetaPrintOperation, Get-MgPrintOperation |
| GET | `/print/printers` | v1.0, beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgPrintPrinter, Get-MgBetaPrintPrinter |
| GET | `/print/printers/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPrintPrinter, Get-MgBetaPrintPrinter |
| PATCH | `/print/printers/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaPrintPrinter, Update-MgPrintPrinter |
| DELETE | `/print/printers/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaPrintPrinter, Remove-MgPrintPrinter |
| GET | `/print/printers/{id}/getCapabilities` | beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgBetaPrintPrinterCapability |
| POST | `/print/printers/{id}/restoreFactoryDefaults` | v1.0, beta | Delegated |  | Printer.ReadWrite.All (Delegated) | Restore-MgBetaPrintPrinterFactoryDefault, Restore-MgPrintPrinterFactoryDefault |
| GET | `/print/printers/{id}/taskTriggers` | v1.0, beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgBetaPrintPrinterTaskTrigger, Get-MgPrintPrinterTaskTrigger |
| POST | `/print/printers/{id}/taskTriggers` | v1.0, beta | Delegated |  | Printer.ReadWrite.All (Delegated) | New-MgBetaPrintPrinterTaskTrigger, New-MgPrintPrinterTaskTrigger |
| GET | `/print/printers/{id}/taskTriggers/{id}` | v1.0, beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgBetaPrintPrinterTaskTrigger, Get-MgPrintPrinterTaskTrigger |
| DELETE | `/print/printers/{id}/taskTriggers/{id}` | v1.0, beta | Delegated |  | Printer.ReadWrite.All (Delegated) | Remove-MgBetaPrintPrinterTaskTrigger, Remove-MgPrintPrinterTaskTrigger |
| POST | `/print/printers/create` | v1.0, beta | Delegated |  | Printer.Create (Delegated) | New-MgPrintPrinter, New-MgBetaPrintPrinter |
| GET | `/print/shares/{id}/printer` | v1.0, beta | Delegated |  | Printer.Read.All (Delegated) | Get-MgPrintSharePrinter, Get-MgBetaPrintSharePrinter |

## Data it exposes

- [printCertificateSigningRequest](https://learn.microsoft.com/graph/api/resources/printcertificatesigningrequest?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerCreateOperation](https://learn.microsoft.com/graph/api/resources/printercreateoperation?view=graph-rest-1.0)
- [printerDefaults](https://learn.microsoft.com/graph/api/resources/printerdefaults?view=graph-rest-1.0)
- [printerLocation](https://learn.microsoft.com/graph/api/resources/printerlocation?view=graph-rest-1.0)
- [printerStatus](https://learn.microsoft.com/graph/api/resources/printerstatus?view=graph-rest-1.0)
- [printOperation](https://learn.microsoft.com/graph/api/resources/printoperation?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [printTaskTrigger](https://learn.microsoft.com/graph/api/resources/printtasktrigger?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [pullPrintPrinterCreateOperation](https://learn.microsoft.com/graph/api/resources/pullprintprintercreateoperation?view=graph-rest-1.0)
