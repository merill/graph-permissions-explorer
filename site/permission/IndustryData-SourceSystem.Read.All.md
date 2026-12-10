# IndustryData-SourceSystem.Read.All

> Allows the app to read source system definitions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-SourceSystem.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: View source system definitions
- Description: Allows the app to read source system definitions without a signed-in user.
- ID: bc167a60-39fe-4865-8b44-78400fc6ed03
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: View source system definitions
- Description: Allows the app to read source system definitions on behalf of the signed-in user.
- ID: 49b7016c-89ae-41e7-bd6f-b7170c5490bf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/sourceSystems` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataSourceSystem |
| GET | `/external/industryData/sourceSystems/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataSourceSystem |
| GET | `/external/industryData/SourceSystems/{id}/sourceSystem` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [sourceSystemDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-sourcesystemdefinition?view=graph-rest-1.0)
