# RoleEligibilitySchedule.Read.Directory

> Allows the app to read the eligible role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes reading directory role templates, and directory roles.

Source: https://graphpermissions.merill.net/permission/RoleEligibilitySchedule.Read.Directory.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all eligible role assignments and role schedules for your company's directory
- Description: Allows the app to read the eligible role-based access control (RBAC) assignments and schedules for your company's directory, without a signed-in user. This includes reading directory role templates, and directory roles.
- ID: ff278e11-4a33-4d0c-83d2-d01dc58929a5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all eligible role assignments for your company's directory
- Description: Allows the app to read the eligible role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user. This includes reading directory role templates, and directory roles.
- ID: eb0788c2-6d4e-4658-8c9e-c0fb8053f03d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilitySchedules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleByCurrentUser |
| GET | `roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [unifiedRoleEligibilitySchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityschedule?view=graph-rest-1.0)
- [unifiedRoleEligibilityScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityscheduleinstance?view=graph-rest-1.0)
