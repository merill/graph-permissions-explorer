# PrivilegedAccess.ReadWrite.AzureAD

> Allows the app to request and manage just in time elevation (including scheduled elevation) of users to Azure AD built-in administrative roles, on behalf of signed-in users.

Source: https://graphpermissions.merill.net/permission/PrivilegedAccess.ReadWrite.AzureAD.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write privileged access to Azure AD roles
- Description: Allows the app to request and manage time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD built-in and custom administrative roles in your organization, without a signed-in user.
- ID: 854d9ab1-6657-4ec8-be45-823027bcd009
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write privileged access to Azure AD
- Description: Allows the app to request and manage just in time elevation (including scheduled elevation) of users to Azure AD built-in administrative roles, on behalf of signed-in users.
- ID: 3c3c74f5-cdaa-4a97-b7e0-4e788bfcfb37
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (34)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/privilegedAccess/azureResources/resources` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignmentRequests` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleSettings` | beta | Delegated | Delegated |  |  |
| POST | `/privilegedAccess/azureResources/resources/register` | beta | Delegated | Delegated |  |  |
| POST | `/privilegedAccess/azureResources/roleAssignmentRequests` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignmentRequests?$filter=resourceId+eq+'{id}'` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignmentRequests/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/privilegedAccess/azureResources/roleAssignmentRequests/{id}/cancel` | beta | Delegated | Delegated |  |  |
| POST | `/privilegedAccess/azureResources/roleAssignmentRequests/{id}/updateRequest` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments?$filter=resourceId+eq+'{id}'` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments/{id}?$filter=resourceId+eq+'{id}'` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments/export?$filter=resourceId+eq+'{id}'` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleDefinitions?$filter=resourceId+eq+'{id}'` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleDefinitions/{id}?$filter=resourceId+eq+'{id}'` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleSettings?$filter=resourceId+eq+'<resourceId>'` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleSettings/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/privilegedAccess/azureResources/roleSettings/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedapproval` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedApproval |
| GET | `/privilegedapproval/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedApproval |
| PATCH | `/privilegedapproval/{id}` | beta | Delegated | Delegated |  | Update-MgBetaPrivilegedApproval |
| GET | `/privilegedroleassignmentrequests` | beta | Delegated | Delegated |  | Get-MgBetaPrivilegedRoleAssignmentRequest |
| POST | `/privilegedroleassignmentrequests` | beta | Delegated | Delegated |  | New-MgBetaPrivilegedRoleAssignmentRequest |
| POST | `/privilegedroleassignmentrequests/{id}/cancel` | beta | Delegated | Delegated |  | Stop-MgBetaPrivilegedRoleAssignmentRequest |
| POST | `/privilegedroleassignmentrequests/my` | beta | Delegated |  | Directory.Read.All (Delegated) |  |
| PUT | `/privilegedroles/{id}/settings` | beta | Delegated | Delegated |  |  |
| GET | `/rolemanagement/directory/rolescheduleinstances` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/roleManagement/directory/roleScheduleInstances(directoryScopeId='@directoryScopeId',appScopeId='@appScopeId',principalId='@principalId',roleDefinitionId='@roleDefinitionId')` | beta | Delegated | Delegated |  | Invoke-MgBetaScheduleRoleManagementDirectory |
| GET | `/rolemanagement/directory/roleschedules` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/roleManagement/directory/roleSchedules(directoryScopeId='@directoryScopeId',appScopeId='@appScopeId',principalId='@principalId',roleDefinitionId='@roleDefinitionId')` | beta | Delegated | Delegated |  | Invoke-MgBetaScheduleRoleManagementDirectoryRole |

## Data it exposes

- [governanceresource](https://learn.microsoft.com/graph/api/resources/governanceresource?view=graph-rest-1.0)
- [governanceroleassignment](https://learn.microsoft.com/graph/api/resources/governanceroleassignment?view=graph-rest-1.0)
- [governanceroleassignmentrequest](https://learn.microsoft.com/graph/api/resources/governanceroleassignmentrequest?view=graph-rest-1.0)
- [governanceroledefinition](https://learn.microsoft.com/graph/api/resources/governanceroledefinition?view=graph-rest-1.0)
- [governancerolesetting](https://learn.microsoft.com/graph/api/resources/governancerolesetting?view=graph-rest-1.0)
- [governanceRuleSetting](https://learn.microsoft.com/graph/api/resources/governancerulesetting?view=graph-rest-1.0)
- [governanceSchedule](https://learn.microsoft.com/graph/api/resources/governanceschedule?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [unifiedRoleScheduleBase](https://learn.microsoft.com/graph/api/resources/unifiedroleschedulebase?view=graph-rest-1.0)
- [unifiedRoleScheduleInstanceBase](https://learn.microsoft.com/graph/api/resources/unifiedrolescheduleinstancebase?view=graph-rest-1.0)
