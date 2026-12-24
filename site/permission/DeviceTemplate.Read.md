# DeviceTemplate.Read

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/DeviceTemplate.Read.html
Data checked: 2026-12-24

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/templates/deviceTemplates/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDirectoryTemplateDeviceTemplate |
| GET | `/directory/templates/deviceTemplates/{id}/owners` | beta | Delegated | Delegated |  | Get-MgBetaDirectoryTemplateDeviceTemplateOwner |

## Data it exposes

- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [deviceTemplate](https://learn.microsoft.com/graph/api/resources/devicetemplate?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
