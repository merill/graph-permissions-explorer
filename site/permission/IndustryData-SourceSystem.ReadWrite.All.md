# IndustryData-SourceSystem.ReadWrite.All

> Allows the app to read and write source system definitions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-SourceSystem.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Manage source system definitions
- Description: Allows the app to read and write source system definitions without a signed-in user.
- ID: 7d866958-e06e-4dd6-91c6-a086b3f5cfeb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage source system definitions
- Description: Allows the app to read and write source system definitions on behalf of the signed-in user.
- ID: 9599f005-05d6-4ea7-b1b1-4929768af5d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/sourceSystems` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataSourceSystem |
| POST | `/external/industryData/sourceSystems` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaExternalIndustryDataSourceSystem |
| GET | `/external/industryData/sourceSystems/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataSourceSystem |
| PATCH | `/external/industryData/sourceSystems/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaExternalIndustryDataSourceSystem |
| DELETE | `/external/industryData/sourceSystems/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalIndustryDataSourceSystem |
| GET | `/external/industryData/SourceSystems/{id}/sourceSystem` | beta | Application, Delegated |  | IndustryData-SourceSystem.Read.All (Application) |  |

## Data it exposes

- [roleGroup](https://learn.microsoft.com/graph/api/resources/industrydata-rolegroup?view=graph-rest-1.0)
- [sourceSystemDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-sourcesystemdefinition?view=graph-rest-1.0)
- [userMatchingSetting](https://learn.microsoft.com/graph/api/resources/industrydata-usermatchingsetting?view=graph-rest-1.0)
