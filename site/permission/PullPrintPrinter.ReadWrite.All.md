# PullPrintPrinter.ReadWrite.All

> Allows the application to read and update pull-print printers on behalf of the signed-in user. Does not allow creating or deleting  pull-print printers or managing member printers.

Source: https://graphpermissions.merill.net/permission/PullPrintPrinter.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and update pull-print printers
- Description: Allows the application to read and update pull-print printers on behalf of the signed-in user. Does not allow creating or deleting  pull-print printers or managing member printers.
- ID: c628c397-5d7f-4c93-ae0f-4680282fd6d5
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/operations/{id}/pullPrintPrinter` | v1.0, beta | Delegated |  | PullPrintPrinter.Read.All (Delegated) |  |
| POST | `/print/operations/{id}/pullPrintPrinter/restoreFactoryDefaults` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/print/pullPrintPrinters` | v1.0, beta | Delegated |  | PullPrintPrinter.Read.All (Delegated) |  |
| GET | `/print/pullPrintPrinters/{id}` | v1.0, beta | Delegated |  | PullPrintPrinter.Read.All (Delegated) |  |
| PATCH | `/print/pullPrintPrinters/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/print/pullPrintPrinters/{id}/restoreFactoryDefaults` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/print/shares/{id}/pullPrintPrinter` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) |  |

## Data it exposes

- [printerBase](https://learn.microsoft.com/graph/api/resources/printerbase?view=graph-rest-1.0)
- [printerDefaults](https://learn.microsoft.com/graph/api/resources/printerdefaults?view=graph-rest-1.0)
- [printerLocation](https://learn.microsoft.com/graph/api/resources/printerlocation?view=graph-rest-1.0)
- [printerShare](https://learn.microsoft.com/graph/api/resources/printershare?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
