# PrivilegedAssignmentSchedule.Remove.AzureADGroup

> Allows the app to delete time-based assignment schedules for access to Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAssignmentSchedule.Remove.AzureADGroup.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Delete assignment schedules for access to Azure AD groups
- Description: Delete time-based assignment schedules for access to Azure AD groups, without a signed-in user.
- ID: 55d1104b-3821-413d-b3ca-e2393d333cd3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Delete assignment schedules for access to Azure AD groups
- Description: Allows the app to delete time-based assignment schedules for access to Azure AD groups, on behalf of the signed-in user.
- ID: ca5fe595-68ff-4dfd-907d-4509501a0e49
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.ReadWrite.AzureADGroup (Application) | New-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest, New-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest |

## Data it exposes

- [privilegedAccessGroupAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedulerequest?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
