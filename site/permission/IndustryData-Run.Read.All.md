# IndustryData-Run.Read.All

> Allows the app to read current and previous IndustryData runs on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-Run.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: View current and previous runs
- Description: Allows the app to read current and previous IndustryData runs without a signed-in user.
- ID: f6f5d10b-3024-4d1d-b674-aae4df4a1a73
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: View current and previous runs
- Description: Allows the app to read current and previous IndustryData runs on behalf of the signed-in user.
- ID: 92685235-50c4-4702-b2c8-36043db6fa79
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/runs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataRun |
| GET | `/external/industryData/runs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataRun |
| GET | `/external/industryData/runs/{id}/getStatistics` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataRunStatistics |

## Data it exposes

- [industryDataRun](https://learn.microsoft.com/graph/api/resources/industrydata-industrydatarun?view=graph-rest-1.0)
- [industryDataRunStatistics](https://learn.microsoft.com/graph/api/resources/industrydata-industrydatarunstatistics?view=graph-rest-1.0)
