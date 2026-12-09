# IndustryData-Run.Start

> Allows the app to view and start IndustryData runs on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-Run.Start.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: View and start runs
- Description: Allows the app to view and start IndustryData runs without a signed-in user.
- ID: 7e429772-5b5e-47c0-8fd6-7279294c8033
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: View and start runs
- Description: Allows the app to view and start IndustryData runs on behalf of the signed-in user.
- ID: f03a6d0e-0989-460f-80b2-e57c8561763e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/runs` | beta | Application, Delegated |  | IndustryData-Run.Read.All (Application) | Get-MgBetaExternalIndustryDataRun |
| GET | `/external/industryData/runs/{id}` | beta | Application, Delegated |  | IndustryData-Run.Read.All (Application) | Get-MgBetaExternalIndustryDataRun |
| GET | `/external/industryData/runs/{id}/getStatistics` | beta | Application, Delegated |  | IndustryData-Run.Read.All (Application) | Get-MgBetaExternalIndustryDataRunStatistics |
| POST | `/external/industryData/runs/start` | beta | Application, Delegated | Application, Delegated |  | Start-MgBetaExternalIndustryDataRun |

## Data it exposes

- [industryDataRun](https://learn.microsoft.com/graph/api/resources/industrydata-industrydatarun?view=graph-rest-1.0)
- [industryDataRunStatistics](https://learn.microsoft.com/graph/api/resources/industrydata-industrydatarunstatistics?view=graph-rest-1.0)
