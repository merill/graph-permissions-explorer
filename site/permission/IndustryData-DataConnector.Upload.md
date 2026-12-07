# IndustryData-DataConnector.Upload

> Allows the app to upload data files to a data connector on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-DataConnector.Upload.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Upload files to a data connector
- Description: Allows the app to upload data files to a data connector without a signed-in user.
- ID: 9334c44b-a7c6-4350-8036-6bf8e02b4c1f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Upload files to a data connector
- Description: Allows the app to upload data files to a data connector on behalf of the signed-in user.
- ID: fc47391d-ab2c-410f-9059-5600f7af660d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/dataConnectors/{id}/microsoft.graph.industryData.azureDataLakeConnector/getUploadSession` | beta | Application, Delegated | Delegated | IndustryData-DataConnector.ReadWrite.All (Application) |  |
| POST | `/external/industryData/dataConnectors/{id}/validate` | beta | Application, Delegated | Delegated | IndustryData-DataConnector.ReadWrite.All (Application) | Test-MgBetaExternalIndustryDataConnector |
| POST | `/external/industryData/inboundFlows/{id}/dataConnector/validate` | beta | Application, Delegated | Delegated | IndustryData-DataConnector.ReadWrite.All (Application) |  |

## Data it exposes

- [fileUploadSession](https://learn.microsoft.com/graph/api/resources/industrydata-fileuploadsession?view=graph-rest-1.0)
