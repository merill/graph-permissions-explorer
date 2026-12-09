# PrintJob.Manage.All

> Allows the application to perform advanced operations like redirecting a print job to another printer without a signed-in user. Also allows the application to read and update the metadata of print jobs.

Source: https://graphpermissions.merill.net/permission/PrintJob.Manage.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Perform advanced operations on print jobs
- Description: Allows the application to perform advanced operations like redirecting a print job to another printer without a signed-in user. Also allows the application to read and update the metadata of print jobs.
- ID: 58a52f47-9e36-4b17-9ebe-ce4ef7f3e6c8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/print/printers/{id}/jobs/{id}` | v1.0, beta | Application |  | PrintJob.ReadWriteBasic.All (Application) | Update-MgBetaPrintPrinterJob, Update-MgPrintPrinterJob |
| POST | `/print/printers/{id}/jobs/{id}/abort` | v1.0, beta | Application |  | PrintJob.ReadWriteBasic.All (Application) | Invoke-MgBetaAbortPrintPrinterJob, Invoke-MgAbortPrintPrinterJob |
| POST | `/print/printers/{id}/jobs/{id}/redirect` | v1.0, beta | Application | Application |  | Invoke-MgBetaRedirectPrintPrinterJob, Invoke-MgRedirectPrintPrinterJob |

## Data it exposes

- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printJob](https://learn.microsoft.com/graph/api/resources/printjob?view=graph-rest-1.0)
