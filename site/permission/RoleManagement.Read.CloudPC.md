# RoleManagement.Read.CloudPC

> Allows the app to read the Cloud PC role-based access control (RBAC) settings, on behalf of the signed-in user.  This includes reading Cloud PC role definitions and role assignments.

Source: https://graphpermissions.merill.net/permission/RoleManagement.Read.CloudPC.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read Cloud PC RBAC settings
- Description: Allows the app to read the Cloud PC role-based access control (RBAC) settings, without a signed-in user.
- ID: 031a549a-bb80-49b6-8032-2068448c6a3c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Cloud PC RBAC settings
- Description: Allows the app to read the Cloud PC role-based access control (RBAC) settings, on behalf of the signed-in user.  This includes reading Cloud PC role definitions and role assignments.
- ID: 9619b88a-8a25-48a7-9571-d23be0337a79
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |

## Data it exposes

- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
