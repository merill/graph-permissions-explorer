# RoleManagement.ReadWrite.Exchange

> Allows the app to read and manage the role-based access control (RBAC) settings for your organization's Exchange Online service, on behalf of the signed-in user. This includes reading, creating, updating, and deleting Exchange management role definitions, role groups, role group membership, role assignments, management scopes, and role assignment policies.

Source: https://graphpermissions.merill.net/permission/RoleManagement.ReadWrite.Exchange.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write Exchange Online RBAC configuration
- Description: Allows the app to read and manage the role-based access control (RBAC) settings for your organization's Exchange Online service, without a signed-in user. This includes reading, creating, updating, and deleting Exchange management role definitions, role groups, role group membership, role assignments, management scopes, and role assignment policies.
- ID: 025d3225-3f02-4882-b4c0-cd5b541a4e80
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Exchange Online RBAC configuration
- Description: Allows the app to read and manage the role-based access control (RBAC) settings for your organization's Exchange Online service, on behalf of the signed-in user. This includes reading, creating, updating, and deleting Exchange management role definitions, role groups, role group membership, role assignments, management scopes, and role assignment policies.
- ID: c1499fe0-52b1-4b22-bed2-7a244e0e879f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/directory/roleAssignments` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryRoleAssignment |
| POST | `/roleManagement/directory/roleAssignments` | beta | Application, Delegated |  |  | New-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryRoleAssignment |
| DELETE | `/roleManagement/directory/roleAssignments/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/exchange/customAppScopes` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeCustomAppScope |
| POST | `/roleManagement/exchange/customAppScopes` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementExchangeCustomAppScope |
| GET | `/roleManagement/exchange/customAppScopes/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeCustomAppScope |
| PATCH | `/roleManagement/exchange/customAppScopes/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementExchangeCustomAppScope |
| DELETE | `/roleManagement/exchange/customAppScopes/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementExchangeCustomAppScope |
| GET | `/roleManagement/exchange/roleassignments` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| POST | `/roleManagement/exchange/roleassignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/roleManagement/exchange/roleassignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| PATCH | `/roleManagement/exchange/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementExchangeRoleAssignment |
| DELETE | `/roleManagement/exchange/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| POST | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| PATCH | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementExchangeRoleDefinition |
| DELETE | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementExchangeRoleDefinition |

## Data it exposes

- [customAppScope](https://learn.microsoft.com/graph/api/resources/customappscope?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
