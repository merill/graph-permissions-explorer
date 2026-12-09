# PullPrintPrinter.Read.All

> Allows the application to read pull-print printers on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/PullPrintPrinter.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read pull-print printers
- Description: Allows the application to read pull-print printers without a signed-in user. 
- ID: f369d3b8-fe98-4772-85e1-b23e7cf41982
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read pull-print printers
- Description: Allows the application to read pull-print printers on behalf of the signed-in user. 
- ID: deac7994-79bc-44c9-8828-01c1a9a96618
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/operations/{id}/pullPrintPrinter` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/print/pullPrintPrinters` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/print/pullPrintPrinters/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/print/shares/{id}/pullPrintPrinter` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [printerShare](https://learn.microsoft.com/graph/api/resources/printershare?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
