# PrintJob.Read.All

> Allows the application to read the metadata and document content of print jobs on behalf of the signed-in user. 

Source: https://graphpermissions.merill.net/permission/PrintJob.Read.All.html
Last changed: 2026-12-10 (1 API added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read print jobs
- Description: Allows the application to read the metadata and document content of print jobs without a signed-in user. 
- ID: ac6f956c-edea-44e4-bd06-64b1b4b9aec9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read print jobs
- Description: Allows the application to read the metadata and document content of print jobs on behalf of the signed-in user. 
- ID: afdd6933-a0d8-40f7-bd1a-b5d778e8624b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

In addition to *PrintJob.Read.All*, the app requires at least the *Printer.Read.All* (or a more privileged permission) because print jobs are stored within printers.

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/printers/{id}/jobs` | v1.0, beta | Application, Delegated |  | PrintJob.ReadBasic.All (Application), PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintPrinterJob, Get-MgPrintPrinterJob |
| GET | `/print/printers/{id}/jobs/{id}` | v1.0, beta | Application, Delegated |  | PrintJob.ReadBasic.All (Application), PrintJob.ReadBasic (Delegated) | Get-MgPrintPrinterJob, Get-MgBetaPrintPrinterJob |
| GET | `/print/printers/{id}/jobs/{id}/documents/{id}` | v1.0, beta | Application, Delegated | Application | PrintJob.Read (Delegated) | Get-MgPrintPrinterJobDocument, Get-MgBetaPrintPrinterJobDocument |
| GET | `/print/printers/{id}/jobs/{id}/documents/{id}/$value` | v1.0, beta | Application, Delegated | Application | PrintJob.Read (Delegated) | Get-MgBetaPrintPrinterJobDocumentContent, Get-MgPrintPrinterJobDocumentContent |
| GET | `/print/printers/{id}/jobs/releaseWait` | v1.0, beta | Application, Delegated |  | PrintJob.ReadBasic.All (Application), PrintJob.ReadBasic (Delegated) |  |
| GET | `/print/pullPrintPrinters/{id}/jobs` | v1.0, beta | Application, Delegated |  | PrintJob.ReadBasic.All (Application), PrintJob.ReadBasic (Delegated) |  |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/shares/{id}/jobs` | v1.0, beta | Application, Delegated |  | PrintJob.ReadBasic.All (Application), PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintShareJob, Get-MgPrintShareJob |
| GET | `/print/shares/{id}/jobs/{id}` | v1.0, beta | Application, Delegated |  | PrintJob.ReadBasic.All (Application), PrintJob.ReadBasic (Delegated) | Get-MgPrintShareJob, Get-MgBetaPrintShareJob |

## Data it exposes

- [printDocument](https://learn.microsoft.com/graph/api/resources/printdocument?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerShare](https://learn.microsoft.com/graph/api/resources/printershare?view=graph-rest-1.0)
- [printJob](https://learn.microsoft.com/graph/api/resources/printjob?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
- [printTask](https://learn.microsoft.com/graph/api/resources/printtask?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
