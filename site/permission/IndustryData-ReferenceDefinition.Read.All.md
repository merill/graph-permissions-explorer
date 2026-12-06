# IndustryData-ReferenceDefinition.Read.All

> Allows the app to read reference definitions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-ReferenceDefinition.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: View reference definitions
- Description: Allows the app to read reference definitions without a signed-in user.
- ID: 6ee891c3-74a4-4148-8463-0c834375dfaf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: View reference definitions
- Description: Allows the app to read reference definitions on behalf of the signed-in user.
- ID: a3f96ffe-cb84-40a8-ac85-582d7ef97c2a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/referenceDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataReferenceDefinition |
| GET | `/external/industryData/roleGroups/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataRoleGroup |

## Data it exposes

- [referenceDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-referencedefinition?view=graph-rest-1.0)
- [roleGroup](https://learn.microsoft.com/graph/api/resources/industrydata-rolegroup?view=graph-rest-1.0)
