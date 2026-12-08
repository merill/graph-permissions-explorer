# RoleManagement.Read.Defender

> Allows the app to read the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user. This includes reading M365 Defender role definitions and role assignments.

Source: https://graphpermissions.merill.net/permission/RoleManagement.Read.Defender.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read M365 Defender RBAC configuration
- Description: Allows the app to read the role-based access control (RBAC) settings for your company's directory, without a signed-in user.
- ID: 4d6e30d1-e64e-4ae7-bf9d-c706cc928cef
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read M365 Defender RBAC configuration
- Description: Allows the app to read the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user. This includes reading M365 Defender role definitions and role assignments.
- ID: dd689728-6eb8-4deb-bd38-2924a935f3de
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/roleManagement/cloudPc/roleAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/defender/customAppScopes` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/rolemanagement/defender/roleassignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/rolemanagement/defender/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/rolemanagement/defender/roledefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/rolemanagement/defender/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [customAppScope](https://learn.microsoft.com/graph/api/resources/customappscope?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentMultiple](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentmultiple?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
