# RoleAssignmentSchedule.Read.Directory

> Allows the app to read the active role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes reading directory role templates, and directory roles.

Source: https://graphpermissions.merill.net/permission/RoleAssignmentSchedule.Read.Directory.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all active role assignments and role schedules for your company's directory
- Description: Allows the app to read the active role-based access control (RBAC) assignments and schedules for your company's directory, without a signed-in user. This includes reading directory role templates, and directory roles.
- ID: d5fe8ce8-684c-4c83-a52c-46e882ce4be1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all active role assignments for your company's directory
- Description: Allows the app to read the active role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes reading directory role templates, and directory roles.
- ID: 344a729c-0285-42c6-9014-f12b9b8d6129
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps` | beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on=parameterValue)` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |

## Data it exposes

- [accessPackageAssignmentRequest](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0)
- [approval](https://learn.microsoft.com/graph/api/resources/approval?view=graph-rest-1.0)
- [approvalStep](https://learn.microsoft.com/graph/api/resources/approvalstep?view=graph-rest-1.0)
- [entitlementmanagement-overview](https://learn.microsoft.com/graph/api/resources/entitlementmanagement-overview?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedulerequest?view=graph-rest-1.0)
- [privilegedidentitymanagement-for-groups-api-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagement-for-groups-api-overview?view=graph-rest-1.0)
- [privilegedidentitymanagementv3-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagementv3-overview?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentSchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedule?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentscheduleinstance?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
