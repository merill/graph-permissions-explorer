# PrivilegedAssignmentSchedule.Read.AzureADGroup

> Allows the app to read time-based assignment schedules for access to Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAssignmentSchedule.Read.AzureADGroup.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read assignment schedules for access to Azure AD groups
- Description: Allows the app to read time-based assignment schedules for access to Azure AD groups, without a signed-in user.
- ID: cd4161cb-f098-48f8-a884-1eda9a42434c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read assignment schedules for access to Azure AD groups
- Description: Allows the app to read time-based assignment schedules for access to Azure AD groups, on behalf of the signed-in user.
- ID: 02a32cc4-7ab5-4b58-879a-0586e0f7c495
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages` | v1.0 | Delegated | Delegated |  | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages/{id}` | v1.0 | Delegated | Delegated |  | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps` | beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/filterByCurrentUser(on='approver')` | v1.0, beta | Delegated | Delegated |  | Invoke-MgFilterEntitlementManagementAccessPackageAssignmentApprovalByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentApprovalByCurrentUser |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances?$filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances/filterByCurrentUser(on=parameterValue)` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstanceByCurrentUser |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentSchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentSchedule |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules?$filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentSchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentSchedule |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentSchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentSchedule |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleByCurrentUser |

## Data it exposes

- [accessPackageAssignmentRequest](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0)
- [approval](https://learn.microsoft.com/graph/api/resources/approval?view=graph-rest-1.0)
- [approvalStage](https://learn.microsoft.com/graph/api/resources/approvalstage?view=graph-rest-1.0)
- [approvalStep](https://learn.microsoft.com/graph/api/resources/approvalstep?view=graph-rest-1.0)
- [entitlementmanagement-overview](https://learn.microsoft.com/graph/api/resources/entitlementmanagement-overview?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentSchedule](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedule?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleInstance](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentscheduleinstance?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedulerequest?view=graph-rest-1.0)
- [privilegedidentitymanagement-for-groups-api-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagement-for-groups-api-overview?view=graph-rest-1.0)
- [privilegedidentitymanagementv3-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagementv3-overview?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
