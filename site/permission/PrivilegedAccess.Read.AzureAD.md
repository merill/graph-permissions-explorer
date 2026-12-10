# PrivilegedAccess.Read.AzureAD

> Allows the app to read time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD built-in and custom administrative roles, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAccess.Read.AzureAD.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read privileged access to Azure AD roles
- Description: Allows the app to read time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD built-in and custom administrative roles in your organization, without a signed-in user.
- ID: 4cdc2547-9148-4295-8d11-be0db1391d6b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read privileged access to Azure AD
- Description: Allows the app to read time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD built-in and custom administrative roles, on behalf of the signed-in user.
- ID: b3a539c9-59cb-4ad5-825a-041ddbdc2bdb
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/privilegedAccess/azureResources/resources` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignmentRequests` | beta | Application | Application |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleSettings` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignmentRequests?$filter=resourceId+eq+'{id}'` | beta | Application | Application |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignmentRequests/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments/{id}?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments/export?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleDefinitions?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleDefinitions/{id}?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleSettings?$filter=resourceId+eq+'<resourceId>'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleSettings/{id}` | beta | Application |  |  |  |
| GET | `/rolemanagement/directory/rolescheduleinstances` | v1.0, beta | Application | Application |  |  |
| GET | `/roleManagement/directory/roleScheduleInstances(directoryScopeId='@directoryScopeId',appScopeId='@appScopeId',principalId='@principalId',roleDefinitionId='@roleDefinitionId')` | beta | Application | Application |  | Invoke-MgBetaScheduleRoleManagementDirectory |
| GET | `/rolemanagement/directory/roleschedules` | v1.0, beta | Application | Application |  |  |
| GET | `/roleManagement/directory/roleSchedules(directoryScopeId='@directoryScopeId',appScopeId='@appScopeId',principalId='@principalId',roleDefinitionId='@roleDefinitionId')` | beta | Application | Application |  | Invoke-MgBetaScheduleRoleManagementDirectoryRole |

## Data it exposes

- [governanceresource](https://learn.microsoft.com/graph/api/resources/governanceresource?view=graph-rest-1.0)
- [governanceroleassignment](https://learn.microsoft.com/graph/api/resources/governanceroleassignment?view=graph-rest-1.0)
- [governanceroleassignmentrequest](https://learn.microsoft.com/graph/api/resources/governanceroleassignmentrequest?view=graph-rest-1.0)
- [governanceroledefinition](https://learn.microsoft.com/graph/api/resources/governanceroledefinition?view=graph-rest-1.0)
- [governancerolesetting](https://learn.microsoft.com/graph/api/resources/governancerolesetting?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [unifiedRoleScheduleBase](https://learn.microsoft.com/graph/api/resources/unifiedroleschedulebase?view=graph-rest-1.0)
- [unifiedRoleScheduleInstanceBase](https://learn.microsoft.com/graph/api/resources/unifiedrolescheduleinstancebase?view=graph-rest-1.0)
