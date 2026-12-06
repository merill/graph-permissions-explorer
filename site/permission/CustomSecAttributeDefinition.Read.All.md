# CustomSecAttributeDefinition.Read.All

> Allows the app to read custom security attribute definitions for the tenant on behalf of a signed in user.

Source: https://graphpermissions.merill.net/permission/CustomSecAttributeDefinition.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read custom security attribute definitions
- Description: Allows the app to read custom security attribute definitions for the tenant without a signed in user.
- ID: b185aa14-d8d2-42c1-a685-0f5596613624
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read custom security attribute definitions
- Description: Allows the app to read custom security attribute definitions for the tenant on behalf of a signed in user.
- ID: ce026878-a0ff-4745-a728-d4fedd086c07
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/attributeSets` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAttributeSet, Get-MgBetaDirectoryAttributeSet |
| GET | `/directory/attributeSets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAttributeSet, Get-MgBetaDirectoryAttributeSet |
| GET | `/directory/customSecurityAttributeDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinition, Get-MgBetaDirectoryCustomSecurityAttributeDefinition |
| GET | `/directory/customSecurityAttributeDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinition, Get-MgBetaDirectoryCustomSecurityAttributeDefinition |
| GET | `/directory/customSecurityAttributeDefinitions/{id}/allowedValues` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinitionAllowedValue, Get-MgBetaDirectoryCustomSecurityAttributeDefinitionAllowedValue |
| GET | `/directory/customSecurityAttributeDefinitions/{id}/allowedValues/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinitionAllowedValue, Get-MgBetaDirectoryCustomSecurityAttributeDefinitionAllowedValue |

## Data it exposes

- [allowedValue](https://learn.microsoft.com/graph/api/resources/allowedvalue?view=graph-rest-1.0)
- [attributeSet](https://learn.microsoft.com/graph/api/resources/attributeset?view=graph-rest-1.0)
- [customSecurityAttributeDefinition](https://learn.microsoft.com/graph/api/resources/customsecurityattributedefinition?view=graph-rest-1.0)
