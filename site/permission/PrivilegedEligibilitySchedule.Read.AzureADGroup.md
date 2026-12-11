# PrivilegedEligibilitySchedule.Read.AzureADGroup

> Allows the app to read time-based eligibility schedules for access to Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedEligibilitySchedule.Read.AzureADGroup.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read eligibility schedules for access to Azure AD groups
- Description: Allows the app to read time-based eligibility schedules for access to Azure AD groups, without a signed-in user.
- ID: edb419d6-7edc-42a3-9345-509bfdf5d87c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read eligibility schedules for access to Azure AD groups
- Description: Allows the app to read time-based eligibility schedules for access to Azure AD groups, on behalf of the signed-in user.
- ID: 8f44f93d-ecef-46ae-a9bf-338508d44d6b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances?filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleInstances/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleInstanceByCurrentUser |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests?$filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/eligibilityScheduleRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequestByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleRequestByCurrentUser |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilitySchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilitySchedule |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules?filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilitySchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilitySchedule |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupEligibilitySchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupEligibilitySchedule |
| GET | `/identityGovernance/privilegedAccess/group/eligibilitySchedules/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupEligibilityScheduleByCurrentUser |

## Data it exposes

- [privilegedAccessGroupEligibilitySchedule](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupeligibilityschedule?view=graph-rest-1.0)
- [privilegedAccessGroupEligibilityScheduleInstance](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupeligibilityscheduleinstance?view=graph-rest-1.0)
- [privilegedAccessGroupEligibilityScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupeligibilityschedulerequest?view=graph-rest-1.0)
