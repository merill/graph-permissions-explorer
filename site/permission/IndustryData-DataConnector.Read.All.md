# IndustryData-DataConnector.Read.All

> Allows the app to read data connectors on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-DataConnector.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: View data connector definitions
- Description: Allows the app to read data connectors without a signed-in user.
- ID: 7ab52c2f-a2ee-4d98-9ebc-725e3934aae2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: View data connector definitions
- Description: Allows the app to read data connectors on behalf of the signed-in user.
- ID: d19c0de5-7ecb-4aba-b090-da35ebcd5425
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/dataConnectors` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataConnector |
| GET | `/external/industryData/dataConnectors/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataConnector |
| GET | `/external/industryData/inboundFlows/{id}/dataConnector` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataInboundFlowDataConnector |

## Data it exposes

- [industryDataConnector](https://learn.microsoft.com/graph/api/resources/industrydata-industrydataconnector?view=graph-rest-1.0)
