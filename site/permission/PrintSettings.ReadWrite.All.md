# PrintSettings.ReadWrite.All

> Allows the application to read and write tenant-wide print settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrintSettings.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write tenant-wide print settings
- Description: Allows the application to read and write tenant-wide print settings on behalf of the signed-in user.
- ID: 9ccc526a-c51c-4e5c-a1fd-74726ef50b8f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/settings` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/print/settings` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [printerDiscoverySettings](https://learn.microsoft.com/graph/api/resources/printerdiscoverysettings?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
- [printSettings](https://learn.microsoft.com/graph/api/resources/printsettings?view=graph-rest-1.0)
