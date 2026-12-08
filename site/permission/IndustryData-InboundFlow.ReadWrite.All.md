# IndustryData-InboundFlow.ReadWrite.All

> Allows the app to read and write inbound data flows on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-InboundFlow.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Manage inbound flow definitions
- Description: Allows the app to read and write inbound data flows without a signed-in user.
- ID: e688c61f-d4c6-4d64-a197-3bcf6ba1d6ad
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage inbound flow definitions
- Description: Allows the app to read and write inbound data flows on behalf of the signed-in user.
- ID: 97044676-2cec-40ee-bd70-38df444c9e70
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/inboundFlows` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataInboundFlow |
| POST | `/external/industryData/inboundFlows` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaExternalIndustryDataInboundFlow |
| GET | `/external/industryData/inboundFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataInboundFlow |
| PATCH | `/external/industryData/inboundFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaExternalIndustryDataInboundFlow |
| DELETE | `/external/industryData/inboundFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalIndustryDataInboundFlow |

## Data it exposes

- [inboundApiFlow](https://learn.microsoft.com/graph/api/resources/industrydata-inboundapiflow?view=graph-rest-1.0)
- [inboundFileFlow](https://learn.microsoft.com/graph/api/resources/industrydata-inboundfileflow?view=graph-rest-1.0)
- [inboundFlow](https://learn.microsoft.com/graph/api/resources/industrydata-inboundflow?view=graph-rest-1.0)
- [industryDataActivity](https://learn.microsoft.com/graph/api/resources/industrydata-industrydataactivity?view=graph-rest-1.0)
- [industryDataConnector](https://learn.microsoft.com/graph/api/resources/industrydata-industrydataconnector?view=graph-rest-1.0)
- [yearTimePeriodDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-yeartimeperioddefinition?view=graph-rest-1.0)
