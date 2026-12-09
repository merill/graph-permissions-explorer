# PullPrintPrinter.FullControl.All

> Allows the application to create, read, update and delete pull-print printers and manage member printers on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PullPrintPrinter.FullControl.All.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Create, read, update and delete pull-print printers and manage member printers
- Description: Allows the application to create, read, update and delete pull-print printers and manage member printers on behalf of the signed-in user.
- ID: ef6b83cd-f762-47ff-97d7-6f6f2d0486ea
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/operations/{id}/pullPrintPrinter` | v1.0, beta | Delegated |  | PullPrintPrinter.Read.All (Delegated) |  |
| POST | `/print/operations/{id}/pullPrintPrinter/restoreFactoryDefaults` | v1.0, beta | Delegated |  | PullPrintPrinter.ReadWrite.All (Delegated) |  |
| GET | `/print/printers/{id}/pullPrintPrinters` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/print/pullPrintPrinters` | v1.0, beta | Delegated |  | PullPrintPrinter.Read.All (Delegated) |  |
| POST | `/print/pullPrintPrinters` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/print/pullPrintPrinters/{id}` | v1.0, beta | Delegated |  | PullPrintPrinter.Read.All (Delegated) |  |
| PATCH | `/print/pullPrintPrinters/{id}` | v1.0, beta | Delegated |  | PullPrintPrinter.ReadWrite.All (Delegated) |  |
| DELETE | `/print/pullPrintPrinters/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/print/pullPrintPrinters/{id}/memberSuggestions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/print/pullPrintPrinters/{id}/printers/{id}/$ref` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/print/pullPrintPrinters/{id}/printers/$ref` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/print/pullPrintPrinters/{id}/restoreFactoryDefaults` | v1.0, beta | Delegated |  | PullPrintPrinter.ReadWrite.All (Delegated) |  |
| GET | `/print/shares/{id}/pullPrintPrinter` | v1.0, beta | Delegated |  | PrinterShare.ReadBasic.All (Delegated) |  |

## Data it exposes

- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerBase](https://learn.microsoft.com/graph/api/resources/printerbase?view=graph-rest-1.0)
- [printerDefaults](https://learn.microsoft.com/graph/api/resources/printerdefaults?view=graph-rest-1.0)
- [printerLocation](https://learn.microsoft.com/graph/api/resources/printerlocation?view=graph-rest-1.0)
- [printerShare](https://learn.microsoft.com/graph/api/resources/printershare?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [pullPrintPrinterCreateOperation](https://learn.microsoft.com/graph/api/resources/pullprintprintercreateoperation?view=graph-rest-1.0)
