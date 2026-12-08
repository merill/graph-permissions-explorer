# RoleEligibilitySchedule.Remove.Directory

> Allows the app to delete the eligible role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RoleEligibilitySchedule.Remove.Directory.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Delete all eligible role assignments of your company's directory
- Description: Delete all eligible privileged role-based access control (RBAC) assignments of your company's directory, without a signed-in user.
- ID: 79c7e69c-0d9f-4eff-97a8-49170a5a08ba
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Delete all eligible role assignments for your company's directory
- Description: Allows the app to delete the eligible role-based access control (RBAC) assignments for your company's directory, on behalf of the signed-in user.
- ID: 58ac4fa2-b484-4d6e-ba97-beee2a574220
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/roleManagement/directory/roleAssignmentScheduleRequests` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.ReadWrite.Directory (Application) | New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, New-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |

## Data it exposes

- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
