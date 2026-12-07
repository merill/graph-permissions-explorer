# PrintJob.Create

> Allows the application to create print jobs on behalf of the signed-in user and upload document content to print jobs that the signed-in user created.

Source: https://graphpermissions.merill.net/permission/PrintJob.Create.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Create print jobs
- Description: Allows the application to create print jobs on behalf of the signed-in user and upload document content to print jobs that the signed-in user created.
- ID: 21f0d9c0-9f13-48b3-94e0-b6b231c7d320
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

In addition to *PrintJob.Create*, the app requires at least the *Printer.Read.All* (or a more privileged permission) because print jobs are stored within printers.

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/print/printers/{id}/jobs` | v1.0 | Delegated | Delegated |  | New-MgPrintPrinterJob |
| POST | `/print/printers/{id}/jobs/{id}/documents/{id}/createUploadSession` | v1.0, beta | Delegated | Delegated |  | New-MgPrintPrinterJobDocumentUploadSession, New-MgBetaPrintPrinterJobDocumentUploadSession |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| POST | `/print/shares/{id}/jobs/{id}/documents/{id}/createuploadsession` | v1.0, beta | Delegated | Delegated |  | New-MgPrintShareJobDocumentUploadSession, New-MgBetaPrintShareJobDocumentUploadSession |
| POST | `/print/shares/{id}/jobs/{id}/start` | v1.0, beta | Delegated | Delegated |  | Start-MgBetaPrintShareJob, Start-MgPrintShareJob |
| POST | `print/printers/{id}/jobs` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerCapabilities](https://learn.microsoft.com/graph/api/resources/printercapabilities?view=graph-rest-1.0)
- [printerShare](https://learn.microsoft.com/graph/api/resources/printershare?view=graph-rest-1.0)
- [printJobStatus](https://learn.microsoft.com/graph/api/resources/printjobstatus?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
- [uploadSession](https://learn.microsoft.com/graph/api/resources/uploadsession?view=graph-rest-1.0)
