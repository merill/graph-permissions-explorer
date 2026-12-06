# IndustryData-TimePeriod.ReadWrite.All

> Allows the app to read and write time period definitions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-TimePeriod.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Manage time period definitions
- Description: Allows the app to read and write time period definitions without a signed-in user.
- ID: 7afa7744-a782-4a32-b8c2-e3db637e8de7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage time period definitions
- Description: Allows the app to read and write time period definitions on behalf of the signed-in user.
- ID: b6d56528-3032-4f9d-830f-5a24a25e6661
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/inboundFlows/{id}/year` | beta | Application, Delegated |  | IndustryData-TimePeriod.Read.All (Application) | Get-MgBetaExternalIndustryDataInboundFlowYear |
| GET | `/external/industryData/years` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataYear |
| POST | `/external/industryData/years` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaExternalIndustryDataYear |
| GET | `/external/industryData/years/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataYear |
| PATCH | `/external/industryData/years/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaExternalIndustryDataYear |
| DELETE | `/external/industryData/years/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalIndustryDataYear |

## Data it exposes

- [referenceDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-referencedefinition?view=graph-rest-1.0)
- [yearReferenceValue](https://learn.microsoft.com/graph/api/resources/industrydata-yearreferencevalue?view=graph-rest-1.0)
- [yearTimePeriodDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-yeartimeperioddefinition?view=graph-rest-1.0)
