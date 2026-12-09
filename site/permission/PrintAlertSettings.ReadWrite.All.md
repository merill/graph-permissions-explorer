# PrintAlertSettings.ReadWrite.All

> 

Source: https://graphpermissions.merill.net/permission/PrintAlertSettings.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/alertSettings` | beta | Delegated | Delegated |  |  |
| PATCH | `/print/alertSettings` | beta | Delegated | Delegated |  |  |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |

## Data it exposes

- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
