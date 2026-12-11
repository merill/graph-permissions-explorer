# IndustryData-ReferenceDefinition.ReadWrite.All

> Allows the app to read and write reference definitions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-ReferenceDefinition.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Manage reference definitions
- Description: Allows the app to read and write reference definitions without a signed-in user.
- ID: bda16293-63d3-45b7-b16b-833841d27d56
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage reference definitions
- Description: Allows the app to read and write reference definitions on behalf of the signed-in user.
- ID: a757d430-be6d-430f-af57-28aabe79d247
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/referenceDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataReferenceDefinition |
| POST | `/external/industryData/referenceDefinitions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaExternalIndustryDataReferenceDefinition |
| GET | `/external/industryData/referenceDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataReferenceDefinition |
| PATCH | `/external/industryData/referenceDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaExternalIndustryDataReferenceDefinition |
| DELETE | `/external/industryData/referenceDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalIndustryDataReferenceDefinition |

## Data it exposes

- [referenceDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-referencedefinition?view=graph-rest-1.0)
