# RoleEligibilitySchedule.ReadWrite.Directory

> Allows the app to read and manage the eligible role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes managing eligible directory role membership, and reading directory role templates, directory roles and eligible memberships.

Source: https://graphpermissions.merill.net/permission/RoleEligibilitySchedule.ReadWrite.Directory.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read, update, and delete all eligible role assignments and schedules for your company's directory
- Description: Allows the app to read and manage the eligible role-based access control (RBAC) assignments and schedules for your company's directory, without a signed-in user. This includes managing eligible directory role membership, and reading directory role templates, directory roles and eligible memberships.
- ID: fee28b28-e1f3-4841-818e-2704dc62245f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read, update, and delete  all eligible role assignments for your company's directory
- Description: Allows the app to read and manage the eligible role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes managing eligible directory role membership, and reading directory role templates, directory roles and eligible memberships.
- ID: 62ade113-f8e0-4bf9-a6ba-5acb31db32fd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilityScheduleRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| POST | `/roleManagement/directory/roleEligibilityScheduleRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, New-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| GET | `/roleManagement/directory/roleEligibilityScheduleRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| POST | `/roleManagement/directory/roleEligibilityScheduleRequests/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, Stop-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| GET | `/roleManagement/directory/roleEligibilityScheduleRequests/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/RoleEligibilityScheduleRequests/filterByCurrentUser(on='principal')` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaFilterRoleManagementDirectoryRoleEligibilityScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilitySchedules` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleByCurrentUser |
| GET | `roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) |  |

## Data it exposes

- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRoleEligibilitySchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityschedule?view=graph-rest-1.0)
- [unifiedRoleEligibilityScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityscheduleinstance?view=graph-rest-1.0)
- [unifiedRoleEligibilityScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityschedulerequest?view=graph-rest-1.0)
