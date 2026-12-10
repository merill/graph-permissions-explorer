# CustomSecAttributeDefinition.ReadWrite.All

> Allows the app to read and write custom security attribute definitions for the tenant on behalf of a signed in user.

Source: https://graphpermissions.merill.net/permission/CustomSecAttributeDefinition.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write custom security attribute definitions
- Description: Allows the app to read and write custom security attribute definitions for the tenant without a signed in user.
- ID: 12338004-21f4-4896-bf5e-b75dfaf1016d
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write custom security attribute definitions
- Description: Allows the app to read and write custom security attribute definitions for the tenant on behalf of a signed in user.
- ID: 8b0160d4-5743-482b-bb27-efc0a485ca4a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/attributeSets` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAttributeSet, Get-MgBetaDirectoryAttributeSet |
| POST | `/directory/attributeSets` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryAttributeSet, New-MgBetaDirectoryAttributeSet |
| GET | `/directory/attributeSets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAttributeSet, Get-MgBetaDirectoryAttributeSet |
| PATCH | `/directory/attributeSets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryAttributeSet, Update-MgBetaDirectoryAttributeSet |
| GET | `/directory/customSecurityAttributeDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinition, Get-MgBetaDirectoryCustomSecurityAttributeDefinition |
| POST | `/directory/customSecurityAttributeDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryCustomSecurityAttributeDefinition, New-MgBetaDirectoryCustomSecurityAttributeDefinition |
| GET | `/directory/customSecurityAttributeDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinition, Get-MgBetaDirectoryCustomSecurityAttributeDefinition |
| PATCH | `/directory/customSecurityAttributeDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryCustomSecurityAttributeDefinition, Update-MgBetaDirectoryCustomSecurityAttributeDefinition |
| GET | `/directory/customSecurityAttributeDefinitions/{id}/allowedValues` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinitionAllowedValue, Get-MgBetaDirectoryCustomSecurityAttributeDefinitionAllowedValue |
| POST | `/directory/customSecurityAttributeDefinitions/{id}/allowedValues` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryCustomSecurityAttributeDefinitionAllowedValue, New-MgBetaDirectoryCustomSecurityAttributeDefinitionAllowedValue |
| GET | `/directory/customSecurityAttributeDefinitions/{id}/allowedValues/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryCustomSecurityAttributeDefinitionAllowedValue, Get-MgBetaDirectoryCustomSecurityAttributeDefinitionAllowedValue |
| PATCH | `/directory/customSecurityAttributeDefinitions/{id}/allowedValues/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryCustomSecurityAttributeDefinitionAllowedValue, Update-MgBetaDirectoryCustomSecurityAttributeDefinitionAllowedValue |

## Data it exposes

- [allowedValue](https://learn.microsoft.com/graph/api/resources/allowedvalue?view=graph-rest-1.0)
- [attributeSet](https://learn.microsoft.com/graph/api/resources/attributeset?view=graph-rest-1.0)
- [customSecurityAttributeDefinition](https://learn.microsoft.com/graph/api/resources/customsecurityattributedefinition?view=graph-rest-1.0)
