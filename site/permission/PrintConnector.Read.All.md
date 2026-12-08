# PrintConnector.Read.All

> Allows the application to read print connectors on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrintConnector.Read.All.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read print connectors
- Description: Allows the application to read print connectors on behalf of the signed-in user.
- ID: d69c2d6d-4f72-4f99-a6b9-663e32f8cf68
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/connectors` | v1.0, beta | Delegated | Delegated |  | Get-MgPrintConnector, Get-MgBetaPrintConnector |
| GET | `/print/connectors/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintConnector, Get-MgPrintConnector |
| GET | `/print/printers/{id}/connectors` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintPrinterConnector, Get-MgPrintPrinterConnector |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |

## Data it exposes

- [printConnector](https://learn.microsoft.com/graph/api/resources/printconnector?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
