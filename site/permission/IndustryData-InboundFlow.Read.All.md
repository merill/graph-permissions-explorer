# IndustryData-InboundFlow.Read.All

> Allows the app to read inbound data flows on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-InboundFlow.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: View inbound flow definitions
- Description: Allows the app to read inbound data flows without a signed-in user.
- ID: 305f6ba2-049a-4b1b-88bb-fe7e08758a00
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: View inbound flow definitions
- Description: Allows the app to read inbound data flows on behalf of the signed-in user.
- ID: cb0774da-a605-42af-959c-32f438fb38f4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/inboundFlows` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataInboundFlow |
| GET | `/external/industryData/inboundFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataInboundFlow |

## Data it exposes

- [inboundFlow](https://learn.microsoft.com/graph/api/resources/industrydata-inboundflow?view=graph-rest-1.0)
