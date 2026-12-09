# RoleManagement.ReadWrite.Defender

> Allows the app to read the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user. This includes reading M365 Defender role definitions and role assignments.

Source: https://graphpermissions.merill.net/permission/RoleManagement.ReadWrite.Defender.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read M365 Defender RBAC configuration
- Description: Allows the app to read the role-based access control (RBAC) settings for your company's directory, without a signed-in user.
- ID: 8b7e8c0a-7e9d-4049-97ec-04b5e1bcaf05
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read M365 Defender RBAC configuration
- Description: Allows the app to read the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user. This includes reading M365 Defender role definitions and role assignments.
- ID: d8914f8f-9f64-4bd1-b4d3-f5a701ed8457
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/roleManagement/cloudPc/roleAssignments` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| POST | `/roleManagement/cloudPC/roleAssignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| DELETE | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/defender/customAppScopes` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| GET | `/roleManagement/defender/roleassignments` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| POST | `/roleManagement/defender/roleassignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/roleManagement/defender/roleassignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| PATCH | `/roleManagement/defender/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/roleManagement/defender/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/rolemanagement/defender/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| POST | `/rolemanagement/defender/roledefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/rolemanagement/defender/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| PATCH | `/rolemanagement/defender/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/rolemanagement/defender/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/roleManagement/deviceManagement/roleDefinitions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementDeviceManagementRoleDefinition |

## Data it exposes

- [customAppScope](https://learn.microsoft.com/graph/api/resources/customappscope?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentMultiple](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentmultiple?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRolePermission](https://learn.microsoft.com/graph/api/resources/unifiedrolepermission?view=graph-rest-1.0)
