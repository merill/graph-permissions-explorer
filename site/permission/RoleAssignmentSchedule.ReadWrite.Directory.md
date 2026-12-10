# RoleAssignmentSchedule.ReadWrite.Directory

> Allows the app to read and manage the active role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes managing active directory role membership, and reading directory role templates, directory roles and active memberships.

Source: https://graphpermissions.merill.net/permission/RoleAssignmentSchedule.ReadWrite.Directory.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read, update, and delete all policies for privileged role assignments of your company's directory
- Description: Allows the app to read, update, and delete policies for privileged role-based access control (RBAC) assignments of your company's directory, without a signed-in user.
- ID: dd199f4a-f148-40a4-a2ec-f0069cc799ec
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read, update, and delete all active role assignments for your company's directory
- Description: Allows the app to read and manage the active role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes managing active directory role membership, and reading directory role templates, directory roles and active memberships.
- ID: 8c026be3-8e26-4774-9372-8d5d6f21daff
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (19)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| PATCH | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated | Delegated |  | Update-MgBetaEntitlementManagementAccessPackageAssignmentApprovalStep |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on=parameterValue)` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| POST | `/roleManagement/directory/roleAssignmentScheduleRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, New-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| POST | `/roleManagement/directory/roleAssignmentScheduleRequests/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, Stop-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| POST | `/roleManagement/directory/roleAssignmentScheduleRequests/{id}/updateRequest` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUpdateRoleManagementDirectoryRoleAssignmentScheduleRequest |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests/filterByCurrentUser(on='principal')` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |

## Data it exposes

- [accessPackageAssignmentRequest](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0)
- [approval](https://learn.microsoft.com/graph/api/resources/approval?view=graph-rest-1.0)
- [approvalStep](https://learn.microsoft.com/graph/api/resources/approvalstep?view=graph-rest-1.0)
- [entitlementmanagement-overview](https://learn.microsoft.com/graph/api/resources/entitlementmanagement-overview?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedulerequest?view=graph-rest-1.0)
- [privilegedidentitymanagement-for-groups-api-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagement-for-groups-api-overview?view=graph-rest-1.0)
- [privilegedidentitymanagementv3-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagementv3-overview?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentSchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedule?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentscheduleinstance?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
