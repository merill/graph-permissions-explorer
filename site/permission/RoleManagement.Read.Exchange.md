# RoleManagement.Read.Exchange

> Allows the app to read the role-based access control (RBAC) settings for your organization's Exchange Online service, on behalf of the signed-in user. This includes reading Exchange management role definitions, role groups, role group membership, role assignments, management scopes, and role assignment policies.

Source: https://graphpermissions.merill.net/permission/RoleManagement.Read.Exchange.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Exchange Online RBAC configuration
- Description: Allows the app to read the role-based access control (RBAC) configuration for your organization's Exchange Online service, without a signed-in user. This includes reading Exchange management role definitions, role groups, role group membership, role assignments, management scopes, and role assignment policies.
- ID: c769435f-f061-4d0b-8ff1-3d39870e5f85
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Exchange Online RBAC configuration
- Description: Allows the app to read the role-based access control (RBAC) settings for your organization's Exchange Online service, on behalf of the signed-in user. This includes reading Exchange management role definitions, role groups, role group membership, role assignments, management scopes, and role assignment policies.
- ID: 3bc15058-7858-4141-b24f-ae43b4e80b52
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/directory/roleAssignments` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/exchange/customAppScopes` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementExchangeCustomAppScope |
| GET | `/roleManagement/exchange/customAppScopes/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementExchangeCustomAppScope |
| GET | `/rolemanagement/exchange/roleassignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementExchangeRoleDefinition |

## Data it exposes

- [customAppScope](https://learn.microsoft.com/graph/api/resources/customappscope?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
