# PrivilegedAssignmentSchedule.ReadWrite.AzureADGroup

> Allows the app to read, create, and delete time-based assignment schedules for access to Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAssignmentSchedule.ReadWrite.AzureADGroup.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read, create, and delete assignment schedules for access to Azure AD groups
- Description: Allows the app to read, create, and delete time-based assignment schedules for access to Azure AD groups, without a signed-in user.
- ID: 41202f2c-f7ab-45be-b001-85c9728b9d69
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read, create, and delete assignment schedules for access to Azure AD groups
- Description: Allows the app to read, create, and delete time-based assignment schedules for access to Azure AD groups, on behalf of the signed-in user.
- ID: 06dbc45d-6708-4ef0-a797-f797ee68bf4b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}` | v1.0, beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages` | v1.0 | Delegated |  | EntitlementManagement.Read.All (Delegated) | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages/{id}` | v1.0 | Delegated |  | EntitlementManagement.Read.All (Delegated) | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| PATCH | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages/{id}` | v1.0 | Delegated | Delegated |  | Update-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| PATCH | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated | Delegated |  | Update-MgBetaEntitlementManagementAccessPackageAssignmentApprovalStep |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/filterByCurrentUser(on='approver')` | v1.0, beta | Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Delegated) | Invoke-MgFilterEntitlementManagementAccessPackageAssignmentApprovalByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentApprovalByCurrentUser |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances?$filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstance |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleInstances/filterByCurrentUser(on=parameterValue)` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleInstanceByCurrentUser |
| POST | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest, New-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests?$filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest |
| POST | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest, Stop-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest |
| POST | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests/{id}/updateRequest` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUpdateIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequest |
| GET | `/identityGovernance/privilegedAccess/group/assignmentScheduleRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequestByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleRequestByCurrentUser |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules?$filter=groupIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentSchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentSchedule |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules?$filter=principalIdeq'{id}'` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentSchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentSchedule |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules/{id}` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentSchedule, Get-MgBetaIdentityGovernancePrivilegedAccessGroupAssignmentSchedule |
| GET | `/identityGovernance/privilegedAccess/group/assignmentSchedules/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated |  | PrivilegedAssignmentSchedule.Read.AzureADGroup (Application) | Invoke-MgFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleByCurrentUser, Invoke-MgBetaFilterIdentityGovernancePrivilegedAccessGroupAssignmentScheduleByCurrentUser |

## Data it exposes

- [accessPackageAssignmentRequest](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0)
- [approval](https://learn.microsoft.com/graph/api/resources/approval?view=graph-rest-1.0)
- [approvalStage](https://learn.microsoft.com/graph/api/resources/approvalstage?view=graph-rest-1.0)
- [approvalStep](https://learn.microsoft.com/graph/api/resources/approvalstep?view=graph-rest-1.0)
- [entitlementmanagement-overview](https://learn.microsoft.com/graph/api/resources/entitlementmanagement-overview?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentSchedule](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedule?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleInstance](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentscheduleinstance?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedulerequest?view=graph-rest-1.0)
- [privilegedidentitymanagement-for-groups-api-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagement-for-groups-api-overview?view=graph-rest-1.0)
- [privilegedidentitymanagementv3-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagementv3-overview?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
