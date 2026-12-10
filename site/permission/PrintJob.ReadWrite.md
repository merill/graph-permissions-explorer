# PrintJob.ReadWrite

> Allows the application to read and update the metadata and document content of print jobs that the signed-in user created.

Source: https://graphpermissions.merill.net/permission/PrintJob.ReadWrite.html
Last changed: 2026-12-10 (1 API added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write user's print jobs
- Description: Allows the application to read and update the metadata and document content of print jobs that the signed-in user created.
- ID: b81dd597-8abb-4b3f-a07a-820b0316ed04
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

In addition to *PrintJob.ReadWrite*, the app requires at least the *Printer.Read.All* (or a more privileged permission) because print jobs are stored within printers.

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/printers/{id}/jobs` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintPrinterJob, Get-MgPrintPrinterJob |
| POST | `/print/printers/{id}/jobs` | v1.0 | Delegated |  | PrintJob.Create (Delegated) | New-MgPrintPrinterJob |
| GET | `/print/printers/{id}/jobs/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintPrinterJob, Get-MgBetaPrintPrinterJob |
| POST | `/print/printers/{id}/jobs/{id}/cancel` | v1.0, beta | Delegated |  | PrintJob.ReadWriteBasic (Delegated) | Stop-MgBetaPrintPrinterJob, Stop-MgPrintPrinterJob |
| GET | `/print/printers/{id}/jobs/{id}/documents/{id}` | v1.0, beta | Delegated |  | PrintJob.Read (Delegated) | Get-MgPrintPrinterJobDocument, Get-MgBetaPrintPrinterJobDocument |
| GET | `/print/printers/{id}/jobs/{id}/documents/{id}/$value` | v1.0, beta | Delegated |  | PrintJob.Read (Delegated) | Get-MgBetaPrintPrinterJobDocumentContent, Get-MgPrintPrinterJobDocumentContent |
| POST | `/print/printers/{id}/jobs/{id}/documents/{id}/createUploadSession` | v1.0, beta | Delegated |  | PrintJob.Create (Delegated) | New-MgPrintPrinterJobDocumentUploadSession, New-MgBetaPrintPrinterJobDocumentUploadSession |
| POST | `/print/printers/{id}/jobs/release` | v1.0, beta | Delegated |  | PrintJob.ReadWriteBasic (Delegated) |  |
| GET | `/print/printers/{id}/jobs/releaseWait` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) |  |
| GET | `/print/pullPrintPrinters/{id}/jobs` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) |  |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/shares/{id}/jobs` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintShareJob, Get-MgPrintShareJob |
| POST | `/print/shares/{id}/jobs` | v1.0 | Delegated |  | PrintJob.ReadWriteBasic (Delegated) | New-MgPrintShareJob |
| GET | `/print/shares/{id}/jobs/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintShareJob, Get-MgBetaPrintShareJob |
| POST | `/print/shares/{id}/jobs/{id}/documents/{id}/createuploadsession` | v1.0, beta | Delegated |  | PrintJob.Create (Delegated) | New-MgPrintShareJobDocumentUploadSession, New-MgBetaPrintShareJobDocumentUploadSession |
| POST | `/print/shares/{id}/jobs/{id}/start` | v1.0, beta | Delegated |  | PrintJob.Create (Delegated) | Start-MgBetaPrintShareJob, Start-MgPrintShareJob |
| POST | `print/printers/{id}/jobs` | beta | Delegated |  | PrintJob.Create (Delegated) |  |
| POST | `print/shares/{id}/jobs` | beta | Delegated |  | PrintJob.ReadWriteBasic (Delegated) |  |

## Data it exposes

- [printDocument](https://learn.microsoft.com/graph/api/resources/printdocument?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerCapabilities](https://learn.microsoft.com/graph/api/resources/printercapabilities?view=graph-rest-1.0)
- [printerShare](https://learn.microsoft.com/graph/api/resources/printershare?view=graph-rest-1.0)
- [printJob](https://learn.microsoft.com/graph/api/resources/printjob?view=graph-rest-1.0)
- [printJobStatus](https://learn.microsoft.com/graph/api/resources/printjobstatus?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
- [printTask](https://learn.microsoft.com/graph/api/resources/printtask?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [uploadSession](https://learn.microsoft.com/graph/api/resources/uploadsession?view=graph-rest-1.0)
