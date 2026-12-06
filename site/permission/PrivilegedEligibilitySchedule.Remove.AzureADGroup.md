# PrivilegedEligibilitySchedule.Remove.AzureADGroup

> Allows the app to delete time-based eligibility schedules for access to Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedEligibilitySchedule.Remove.AzureADGroup.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Delete eligibility schedules for access to Azure AD groups
- Description: Delete time-based eligibility schedules for access to Azure AD groups, without a signed-in user.
- ID: 55745561-7572-4314-a737-a2c2a1b0dd2e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Delete eligibility schedules for access to Azure AD groups
- Description: Allows the app to delete time-based eligibility schedules for access to Azure AD groups, on behalf of the signed-in user.
- ID: c5ea9ab4-9b41-4c09-a400-53e652fb5096
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.ReadWrite.AzureADGroup (Application) | New-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, New-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |

## Data it exposes

- [privilegedAccessGroupEligibilityScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupeligibilityschedulerequest?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
