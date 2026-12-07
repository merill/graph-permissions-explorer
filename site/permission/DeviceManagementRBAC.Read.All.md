# DeviceManagementRBAC.Read.All

> Allows the app to read the properties relating to the Microsoft Intune Role-Based Access Control (RBAC) settings.

Source: https://graphpermissions.merill.net/permission/DeviceManagementRBAC.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Microsoft Intune RBAC settings
- Description: Allows the app to read the properties relating to the Microsoft Intune Role-Based Access Control (RBAC) settings, without a signed-in user.
- ID: 58ca0d9a-1575-47e1-a3cb-007ef2e4583b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Microsoft Intune RBAC settings
- Description: Allows the app to read the properties relating to the Microsoft Intune Role-Based Access Control (RBAC) settings.
- ID: 49f0cc30-024c-4dfd-ab3e-82e137ee5431
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (62)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| GET | `/deviceManagement/getAssignedRoleDetails` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementAssignedRoleDetail |
| GET | `/deviceManagement/getAssignedRoleIdsForLoggedInUser` | beta |  |  |  |  |
| GET | `/deviceManagement/getEffectivePermissions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementEffectivePermission |
| GET | `/devicemanagement/geteffectivepermissionsscope={id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/getRoleScopeTagsByIds` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/getRoleScopeTagsByResource` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/operationApprovalPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/operationApprovalPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/operationApprovalPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/operationApprovalPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/operationApprovalPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/operationApprovalPolicies/getApprovableOperations` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/operationapprovalpolicies/getoperationsallowedapproval` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/operationApprovalPolicies/getOperationsRequiringApproval` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/operationApprovalPolicies/retrieveApprovableOperations` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/operationApprovalPolicies/retrieveOperationsRequiringApproval` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/operationApprovalRequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/operationApprovalRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/operationApprovalRequests/{id}/approve` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/operationApprovalRequests/{id}/cancelApproval` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/operationApprovalRequests/{id}/reject` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/operationApprovalRequests/cancelMyRequest` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/operationapprovalrequests/getmyrequestbyid` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/operationapprovalrequests/getmyrequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/operationapprovalrequests/getrequeststatus` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/operationApprovalRequests/retrieveMyRequestById` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/operationApprovalRequests/retrieveMyRequests` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/operationApprovalRequests/retrieveRequestStatus` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/resourceOperations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementResourceOperation, Get-MgBetaDeviceManagementResourceOperation |
| GET | `/deviceManagement/resourceOperations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementResourceOperation, Get-MgBetaDeviceManagementResourceOperation |
| GET | `/deviceManagement/resourceOperations/{id}/getScopesForUser` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/retrieveUserRoleDetail` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleAssignment, Get-MgBetaDeviceManagementRoleAssignment |
| GET | `/deviceManagement/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleAssignment, Get-MgBetaDeviceManagementRoleAssignment |
| GET | `/deviceManagement/roleDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinition, Get-MgBetaDeviceManagementRoleDefinition |
| GET | `/deviceManagement/roleDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinition, Get-MgBetaDeviceManagementRoleDefinition |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinitionRoleAssignment, Get-MgBetaDeviceManagementRoleDefinitionRoleAssignment |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinitionRoleAssignment, Get-MgBetaDeviceManagementRoleDefinitionRoleAssignment |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/getRoleScopeTagsById` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/hasCustomRoleScopeTag` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/roleDefinition` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinitionRoleAssignmentRoleDefinition, Get-MgBetaDeviceManagementRoleDefinitionRoleAssignmentRoleDefinition |
| GET | `/deviceManagement/roleScopeTags` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRoleScopeTag |
| GET | `/deviceManagement/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRoleScopeTag |
| POST | `/deviceManagement/roleScopeTags/getRoleScopeTagsById` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleScopeTags/hasCustomRoleScopeTag` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/scopedForResource` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/tenantAttachRBAC/getState` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/roleManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaRoleManagement |
| GET | `/roleManagement/cloudPc/roleAssignments` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/deviceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaRoleManagementDeviceManagement |
| GET | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| GET | `/rolemanagement/devicemanagement/roleassignments/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |

## Data it exposes

- [tenantAttachRBACState](https://learn.microsoft.com/graph/api/resources/intune-devices-tenantattachrbacstate?view=graph-rest-1.0)
- [deviceAndAppManagementAssignedRoleDetail](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementassignedroledetail?view=graph-rest-1.0)
- [deviceAndAppManagementAssignedRoleDetails](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementassignedroledetails?view=graph-rest-1.0)
- [deviceAndAppManagementRoleAssignment](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementroleassignment?view=graph-rest-1.0)
- [deviceAndAppManagementRoleDefinition](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementroledefinition?view=graph-rest-1.0)
- [operationApprovalPolicy](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicy?view=graph-rest-1.0)
- [intune-rbac-operationapprovalpolicyplatform](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicyplatform?view=graph-rest-1.0)
- [operationApprovalPolicySet](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicyset?view=graph-rest-1.0)
- [intune-rbac-operationapprovalpolicytype](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicytype?view=graph-rest-1.0)
- [operationApprovalRequest](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequest?view=graph-rest-1.0)
- [operationApprovalRequestEntityStatus](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequestentitystatus?view=graph-rest-1.0)
- [intune-rbac-operationapprovalsource](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalsource?view=graph-rest-1.0)
- [rbacApplicationMultiple](https://learn.microsoft.com/graph/api/resources/intune-rbac-rbacapplicationmultiple?view=graph-rest-1.0)
- [resourceOperation](https://learn.microsoft.com/graph/api/resources/intune-rbac-resourceoperation?view=graph-rest-1.0)
- [roleAssignment](https://learn.microsoft.com/graph/api/resources/intune-rbac-roleassignment?view=graph-rest-1.0)
- [roleDefinition](https://learn.microsoft.com/graph/api/resources/intune-rbac-roledefinition?view=graph-rest-1.0)
- [roleManagement](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolemanagement?view=graph-rest-1.0)
- [rolePermission](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolepermission?view=graph-rest-1.0)
- [roleScopeTag](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolescopetag?view=graph-rest-1.0)
- [roleScopeTagAutoAssignment](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolescopetagautoassignment?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentMultiple](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentmultiple?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
