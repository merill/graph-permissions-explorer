# PrintSettings.Read.All

> Allows the application to read tenant-wide print settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrintSettings.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read tenant-wide print settings
- Description: Allows the application to read tenant-wide print settings without a signed-in user.
- ID: b5991872-94cf-4652-9765-29535087c6d8
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read tenant-wide print settings
- Description: Allows the application to read tenant-wide print settings on behalf of the signed-in user.
- ID: 490f32fd-d90f-4dd7-a601-ff6cdc1a3f6c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/settings` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
- [printSettings](https://learn.microsoft.com/graph/api/resources/printsettings?view=graph-rest-1.0)
