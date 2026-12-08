# DeviceManagementRBAC.ReadWrite.All

> Allows the app to read and write the properties relating to the Microsoft Intune Role-Based Access Control (RBAC) settings.

Source: https://graphpermissions.merill.net/permission/DeviceManagementRBAC.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write Microsoft Intune RBAC settings
- Description: Allows the app to read and write the properties relating to the Microsoft Intune Role-Based Access Control (RBAC) settings, without a signed-in user.
- ID: e330c4f0-4170-414e-a55a-2f022ec2b57b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Microsoft Intune RBAC settings
- Description: Allows the app to read and write the properties relating to the Microsoft Intune Role-Based Access Control (RBAC) settings.
- ID: 0c5e8a55-87a6-4556-93ab-adc52c4d862d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (96)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| PATCH | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceManagement, Update-MgBetaDeviceManagement |
| GET | `/deviceManagement/getAssignedRoleDetails` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementAssignedRoleDetail |
| GET | `/deviceManagement/getAssignedRoleIdsForLoggedInUser` | beta |  |  |  |  |
| GET | `/deviceManagement/getEffectivePermissions` | v1.0, beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaDeviceManagementEffectivePermission |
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
| GET | `/deviceManagement/operationApprovalRequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/operationApprovalRequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/operationApprovalRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/operationApprovalRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/operationApprovalRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/operationapprovalrequests/getmyrequestbyid` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/operationapprovalrequests/getmyrequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/operationapprovalrequests/getrequeststatus` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/resourceOperations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementResourceOperation, Get-MgBetaDeviceManagementResourceOperation |
| POST | `/deviceManagement/resourceOperations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementResourceOperation, New-MgBetaDeviceManagementResourceOperation |
| GET | `/deviceManagement/resourceOperations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementResourceOperation, Get-MgBetaDeviceManagementResourceOperation |
| PATCH | `/deviceManagement/resourceOperations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementResourceOperation, Update-MgBetaDeviceManagementResourceOperation |
| DELETE | `/deviceManagement/resourceOperations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementResourceOperation, Remove-MgBetaDeviceManagementResourceOperation |
| GET | `/deviceManagement/resourceOperations/{id}/getScopesForUser` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleAssignment, Get-MgBetaDeviceManagementRoleAssignment |
| POST | `/deviceManagement/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementRoleAssignment, New-MgBetaDeviceManagementRoleAssignment |
| GET | `/deviceManagement/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleAssignment, Get-MgBetaDeviceManagementRoleAssignment |
| PATCH | `/deviceManagement/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementRoleAssignment, Update-MgBetaDeviceManagementRoleAssignment |
| DELETE | `/deviceManagement/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementRoleAssignment, Remove-MgBetaDeviceManagementRoleAssignment |
| GET | `/deviceManagement/roleDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinition, Get-MgBetaDeviceManagementRoleDefinition |
| POST | `/deviceManagement/roleDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementRoleDefinition, New-MgBetaDeviceManagementRoleDefinition |
| GET | `/deviceManagement/roleDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinition, Get-MgBetaDeviceManagementRoleDefinition |
| PATCH | `/deviceManagement/roleDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementRoleDefinition, Update-MgBetaDeviceManagementRoleDefinition |
| DELETE | `/deviceManagement/roleDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementRoleDefinition, Remove-MgBetaDeviceManagementRoleDefinition |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinitionRoleAssignment, Get-MgBetaDeviceManagementRoleDefinitionRoleAssignment |
| POST | `/deviceManagement/roleDefinitions/{id}/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementRoleDefinitionRoleAssignment, New-MgBetaDeviceManagementRoleDefinitionRoleAssignment |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinitionRoleAssignment, Get-MgBetaDeviceManagementRoleDefinitionRoleAssignment |
| PATCH | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementRoleDefinitionRoleAssignment, Update-MgBetaDeviceManagementRoleDefinitionRoleAssignment |
| DELETE | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementRoleDefinitionRoleAssignment, Remove-MgBetaDeviceManagementRoleDefinitionRoleAssignment |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/getRoleScopeTagsById` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/microsoft.graph.deviceAndAppManagementRoleAssignment/roleScopeTags/hasCustomRoleScopeTag` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/roleDefinition` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRoleDefinitionRoleAssignmentRoleDefinition, Get-MgBetaDeviceManagementRoleDefinitionRoleAssignmentRoleDefinition |
| PATCH | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/roleDefinition` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/roleDefinitions/{id}/roleAssignments/{id}/roleDefinition` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/roleScopeTags` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRoleScopeTag |
| POST | `/deviceManagement/roleScopeTags` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementRoleScopeTag |
| GET | `/deviceManagement/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRoleScopeTag |
| PATCH | `/deviceManagement/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementRoleScopeTag |
| DELETE | `/deviceManagement/roleScopeTags/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementRoleScopeTag |
| POST | `/deviceManagement/roleScopeTags/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/roleScopeTags/getRoleScopeTagsById` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/roleScopeTags/hasCustomRoleScopeTag` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/scopedForResource` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/tenantAttachRBAC/enable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/tenantAttachRBAC/getState` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/roleManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaRoleManagement |
| PATCH | `/roleManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaRoleManagement |
| PATCH | `/rolemanagement/cloudpc/roleassignments` | beta | Application, Delegated |  | CloudPC.ReadWrite.All (Application) |  |
| GET | `/roleManagement/cloudPc/roleAssignments` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| POST | `/roleManagement/cloudPC/roleAssignments` | beta | Application, Delegated |  | CloudPC.ReadWrite.All (Application) | New-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| PATCH | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementCloudPcRoleAssignment |
| DELETE | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementCloudPcRoleAssignment |
| POST | `/rolemanagement/cloudpc/roledefinitions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| PATCH | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementCloudPcRoleDefinition |
| DELETE | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/deviceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaRoleManagementDeviceManagement |
| PATCH | `/roleManagement/deviceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaRoleManagementDeviceManagement |
| GET | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| POST | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated |  | CloudPC.ReadWrite.All (Application) | New-MgBetaRoleManagementDeviceManagementRoleAssignment |
| PATCH | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated |  | CloudPC.ReadWrite.All (Application) |  |
| GET | `/rolemanagement/devicemanagement/roleassignments/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| DELETE | `/rolemanagement/devicemanagement/roleassignments/{id}` | beta | Application, Delegated |  | CloudPC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementDeviceManagementRoleAssignment |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| POST | `/roleManagement/deviceManagement/roleDefinitions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| PATCH | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementDeviceManagementRoleDefinition |
| DELETE | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementDeviceManagementRoleDefinition |

## Data it exposes

- [tenantAttachRBACState](https://learn.microsoft.com/graph/api/resources/intune-devices-tenantattachrbacstate?view=graph-rest-1.0)
- [deviceAndAppManagementAssignedRoleDetails](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementassignedroledetails?view=graph-rest-1.0)
- [deviceAndAppManagementRoleAssignment](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementroleassignment?view=graph-rest-1.0)
- [deviceAndAppManagementRoleDefinition](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementroledefinition?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/intune-rbac-identityset?view=graph-rest-1.0)
- [operationApprovalPolicy](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicy?view=graph-rest-1.0)
- [intune-rbac-operationapprovalpolicyplatform](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicyplatform?view=graph-rest-1.0)
- [operationApprovalPolicySet](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicyset?view=graph-rest-1.0)
- [intune-rbac-operationapprovalpolicytype](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicytype?view=graph-rest-1.0)
- [operationApprovalRequest](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequest?view=graph-rest-1.0)
- [intune-rbac-operationapprovalrequeststatus](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequeststatus?view=graph-rest-1.0)
- [rbacApplicationMultiple](https://learn.microsoft.com/graph/api/resources/intune-rbac-rbacapplicationmultiple?view=graph-rest-1.0)
- [resourceOperation](https://learn.microsoft.com/graph/api/resources/intune-rbac-resourceoperation?view=graph-rest-1.0)
- [roleAssignment](https://learn.microsoft.com/graph/api/resources/intune-rbac-roleassignment?view=graph-rest-1.0)
- [intune-rbac-roleassignmentscopetype](https://learn.microsoft.com/graph/api/resources/intune-rbac-roleassignmentscopetype?view=graph-rest-1.0)
- [roleDefinition](https://learn.microsoft.com/graph/api/resources/intune-rbac-roledefinition?view=graph-rest-1.0)
- [roleManagement](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolemanagement?view=graph-rest-1.0)
- [rolePermission](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolepermission?view=graph-rest-1.0)
- [roleScopeTag](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolescopetag?view=graph-rest-1.0)
- [roleScopeTagAutoAssignment](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolescopetagautoassignment?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentTarget](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmenttarget?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentMultiple](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentmultiple?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRolePermission](https://learn.microsoft.com/graph/api/resources/unifiedrolepermission?view=graph-rest-1.0)
