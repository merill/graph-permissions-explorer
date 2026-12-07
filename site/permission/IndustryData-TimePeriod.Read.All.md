# IndustryData-TimePeriod.Read.All

> Allows the app to read time period definitions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-TimePeriod.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read time period definitions
- Description: Allows the app to read time period definitions without a signed-in user.
- ID: 7c55c952-b095-4c23-a522-022bce4cc1e3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read time period definitions
- Description: Allows the app to read time period definitions on behalf of the signed-in user.
- ID: c9d51f28-8ccd-42b2-a836-fd8fe9ebf2ae
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/inboundFlows/{id}/year` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataInboundFlowYear |
| GET | `/external/industryData/years` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataYear |
| GET | `/external/industryData/years/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataYear |

## Data it exposes

- [yearTimePeriodDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-yeartimeperioddefinition?view=graph-rest-1.0)
