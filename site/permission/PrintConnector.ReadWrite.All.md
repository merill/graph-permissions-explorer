# PrintConnector.ReadWrite.All

> Allows the application to read and write print connectors on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrintConnector.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read and write print connectors
- Description: Allows the application to read and write print connectors on behalf of the signed-in user.
- ID: 79ef9967-7d59-4213-9c64-4b10687637d8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/print/connectors` | v1.0, beta | Delegated |  | PrintConnector.Read.All (Delegated) | Get-MgPrintConnector, Get-MgBetaPrintConnector |
| GET | `/print/connectors/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaPrintConnector, Get-MgPrintConnector |
| PATCH | `/print/connectors/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaPrintConnector, Update-MgPrintConnector |
| DELETE | `/print/connectors/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgPrintConnector, Remove-MgBetaPrintConnector |
| GET | `/print/printers/{id}/connectors` | v1.0, beta | Delegated |  | PrintConnector.Read.All (Delegated) | Get-MgBetaPrintPrinterConnector, Get-MgPrintPrinterConnector |
| GET | `/print/services` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgPrintService, Get-MgBetaPrintService |
| GET | `/print/services/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintService, Get-MgPrintService |
| GET | `/print/services/{id}/endpoints` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |
| GET | `/print/services/{id}/endpoints/{id}` | v1.0, beta | Delegated |  | PrintJob.ReadBasic (Delegated) | Get-MgBetaPrintServiceEndpoint, Get-MgPrintServiceEndpoint |

## Data it exposes

- [printConnector](https://learn.microsoft.com/graph/api/resources/printconnector?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printerLocation](https://learn.microsoft.com/graph/api/resources/printerlocation?view=graph-rest-1.0)
- [printService](https://learn.microsoft.com/graph/api/resources/printservice?view=graph-rest-1.0)
- [printServiceEndpoint](https://learn.microsoft.com/graph/api/resources/printserviceendpoint?view=graph-rest-1.0)
