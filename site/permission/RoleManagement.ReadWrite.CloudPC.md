# RoleManagement.ReadWrite.CloudPC

> Allows the app to read and manage the Cloud PC role-based access control (RBAC) settings, on behalf of the signed-in user. This includes reading and managing Cloud PC role definitions and role assignments.

Source: https://graphpermissions.merill.net/permission/RoleManagement.ReadWrite.CloudPC.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all Cloud PC RBAC settings
- Description: Allows the app to read and manage the Cloud PC role-based access control (RBAC) settings, without a signed-in user. This includes reading and managing Cloud PC role definitions and memberships.
- ID: 274d0592-d1b6-44bd-af1d-26d259bcb43a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Cloud PC RBAC settings
- Description: Allows the app to read and manage the Cloud PC role-based access control (RBAC) settings, on behalf of the signed-in user. This includes reading and managing Cloud PC role definitions and role assignments.
- ID: 501d06f8-07b8-4f18-b5c6-c191a4af7a82
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/rolemanagement/cloudpc/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | New-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| PATCH | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Update-MgBetaRoleManagementCloudPcRoleDefinition |
| DELETE | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| POST | `/roleManagement/deviceManagement/roleDefinitions` | beta | Application, Delegated |  | RoleManagement.ReadWrite.Defender (Application) | New-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| PATCH | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Update-MgBetaRoleManagementDeviceManagementRoleDefinition |
| DELETE | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementDeviceManagementRoleDefinition |

## Data it exposes

- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRolePermission](https://learn.microsoft.com/graph/api/resources/unifiedrolepermission?view=graph-rest-1.0)
