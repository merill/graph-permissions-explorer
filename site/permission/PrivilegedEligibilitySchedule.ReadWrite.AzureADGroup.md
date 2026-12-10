# PrivilegedEligibilitySchedule.ReadWrite.AzureADGroup

> Allows the app to read, create, and delete time-based eligibility schedules for access to Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedEligibilitySchedule.ReadWrite.AzureADGroup.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read, create, and delete eligibility schedules for access to Azure AD groups
- Description: Allows the app to read, create, and delete time-based eligibility schedules for access to Azure AD groups, without a signed-in user.
- ID: 618b6020-bca8-4de6-99f6-ef445fa4d857
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read, create, and delete eligibility schedules for access to Azure AD groups
- Description: Allows the app to read, create, and delete time-based eligibility schedules for access to Azure AD groups, on behalf of the signed-in user.
- ID: ba974594-d163-484e-ba39-c330d5897667
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances?filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstanceByCurrentUser |
| POST | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, New-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests?$filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests/{id}` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| POST | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, Stop-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequestByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequestByCurrentUser |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilitySchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilitySchedule |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules?filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilitySchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilitySchedule |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules/{id}` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilitySchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilitySchedule |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated |  | PrivilegedEligibilitySchedule.Read.AzureADGroup (Application) | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleByCurrentUser |

## Data it exposes

- [privilegedAccessGroupEligibilitySchedule](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupeligibilityschedule?view=graph-rest-1.0)
- [privilegedAccessGroupEligibilityScheduleInstance](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupeligibilityscheduleinstance?view=graph-rest-1.0)
- [privilegedAccessGroupEligibilityScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupeligibilityschedulerequest?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
