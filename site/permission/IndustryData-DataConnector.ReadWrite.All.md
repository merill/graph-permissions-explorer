# IndustryData-DataConnector.ReadWrite.All

> Allows the app to read and write data connectors on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-DataConnector.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Manage data connector definitions
- Description: Allows the app to read and write data connectors without a signed-in user.
- ID: eda0971c-482e-4345-b28f-69c309cb8a34
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage data connector definitions
- Description: Allows the app to read and write data connectors on behalf of the signed-in user.
- ID: 5ce933ac-3997-4280-aed0-cc072e5c062a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/dataConnectors` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataConnector |
| POST | `/external/industryData/dataConnectors` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaExternalIndustryDataConnector |
| GET | `/external/industryData/dataConnectors/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataConnector |
| PATCH | `/external/industryData/dataConnectors/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaExternalIndustryDataConnector |
| DELETE | `/external/industryData/dataConnectors/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalIndustryDataConnector |
| GET | `/external/industryData/dataConnectors/{id}/microsoft.graph.industryData.azureDataLakeConnector/getUploadSession` | beta | Application, Delegated | Application | IndustryData-DataConnector.Upload (Delegated) |  |
| POST | `/external/industryData/dataConnectors/{id}/validate` | beta | Application, Delegated | Application | IndustryData-DataConnector.Upload (Delegated) | Test-MgBetaExternalIndustryDataConnector |
| PATCH | `/external/industrydata/inboundflows/{id}/dataconnector` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/external/industryData/inboundFlows/{id}/dataConnector` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataInboundFlowDataConnector |
| POST | `/external/industryData/inboundFlows/{id}/dataConnector/validate` | beta | Application, Delegated | Application | IndustryData-DataConnector.Upload (Delegated) |  |

## Data it exposes

- [apiDataConnector](https://learn.microsoft.com/graph/api/resources/industrydata-apidataconnector?view=graph-rest-1.0)
- [azureDataLakeConnector](https://learn.microsoft.com/graph/api/resources/industrydata-azuredatalakeconnector?view=graph-rest-1.0)
- [credential](https://learn.microsoft.com/graph/api/resources/industrydata-credential?view=graph-rest-1.0)
- [fileFormatReferenceValue](https://learn.microsoft.com/graph/api/resources/industrydata-fileformatreferencevalue?view=graph-rest-1.0)
- [fileUploadSession](https://learn.microsoft.com/graph/api/resources/industrydata-fileuploadsession?view=graph-rest-1.0)
- [industryDataConnector](https://learn.microsoft.com/graph/api/resources/industrydata-industrydataconnector?view=graph-rest-1.0)
- [oneRosterApiDataConnector](https://learn.microsoft.com/graph/api/resources/industrydata-onerosterapidataconnector?view=graph-rest-1.0)
- [referenceDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-referencedefinition?view=graph-rest-1.0)
