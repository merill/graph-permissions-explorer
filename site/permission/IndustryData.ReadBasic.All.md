# IndustryData.ReadBasic.All

> Allows the app to read basic Industry Data service and resource information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData.ReadBasic.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: View basic service and resource information
- Description: Allows the app to read basic service and resource information without a signed-in user.
- ID: 4f5ac95f-62fd-472c-b60f-125d24ca0bc5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read basic Industry Data service and resource definitions
- Description: Allows the app to read basic Industry Data service and resource information on behalf of the signed-in user.
- ID: 60382b96-1f5e-46ea-a544-0407e489e588
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industryData/operations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataOperation |
| GET | `/external/industryData/operations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataOperation |
| GET | `/external/industryData/referenceDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataReferenceDefinition |
| GET | `/external/industryData/roleGroups` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataRoleGroup |

## Data it exposes

- [fileValidateOperation](https://learn.microsoft.com/graph/api/resources/industrydata-filevalidateoperation?view=graph-rest-1.0)
- [referenceDefinition](https://learn.microsoft.com/graph/api/resources/industrydata-referencedefinition?view=graph-rest-1.0)
- [roleGroup](https://learn.microsoft.com/graph/api/resources/industrydata-rolegroup?view=graph-rest-1.0)
