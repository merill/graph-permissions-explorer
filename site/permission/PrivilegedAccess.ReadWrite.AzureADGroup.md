# PrivilegedAccess.ReadWrite.AzureADGroup

> Allows the app to request and manage time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAccess.ReadWrite.AzureADGroup.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write privileged access to Azure AD groups
- Description: Allows the app to request and manage time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD groups in your organization, without a signed-in user.
- ID: 2f6817f8-7b12-4f0f-bc18-eeaf60705a9e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write privileged access to Azure AD groups
- Description: Allows the app to request and manage time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD groups, on behalf of the signed-in user.
- ID: 32531c59-1f32-461f-b8df-6f8a3b89f73b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (24)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/privilegedAccess/group/resources` | v1.0, beta | Application, Delegated |  | PrivilegedAccess.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupResource, Get-MgBetaIdentityGovernancePrivilegedAccessGroupResource |
| GET | `/identityGovernance/privilegedAccess/group/resources/{id}` | v1.0, beta | Application, Delegated |  | PrivilegedAccess.Read.AzureADGroup (Application) | Get-MgIdentityGovernancePrivilegedAccessGroupResource, Get-MgBetaIdentityGovernancePrivilegedAccessGroupResource |
| GET | `/privilegedAccess/azureResources/resources` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignmentRequests` | beta | Delegated |  | PrivilegedAccess.ReadWrite.AzureAD (Delegated) |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleSettings` | beta | Delegated | Delegated |  |  |
| POST | `/privilegedAccess/azureResources/resources/register` | beta | Delegated | Delegated |  |  |
| POST | `/privilegedAccess/azureResources/roleAssignmentRequests` | beta | Delegated | Delegated |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignmentRequests?$filter=resourceId+eq+'{id}'` | beta | Delegated |  | PrivilegedAccess.ReadWrite.AzureAD (Delegated) |  |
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

## Data it exposes

- [governanceresource](https://learn.microsoft.com/graph/api/resources/governanceresource?view=graph-rest-1.0)
- [governanceroleassignment](https://learn.microsoft.com/graph/api/resources/governanceroleassignment?view=graph-rest-1.0)
- [governanceroleassignmentrequest](https://learn.microsoft.com/graph/api/resources/governanceroleassignmentrequest?view=graph-rest-1.0)
- [governanceroledefinition](https://learn.microsoft.com/graph/api/resources/governanceroledefinition?view=graph-rest-1.0)
- [governancerolesetting](https://learn.microsoft.com/graph/api/resources/governancerolesetting?view=graph-rest-1.0)
- [governanceRuleSetting](https://learn.microsoft.com/graph/api/resources/governancerulesetting?view=graph-rest-1.0)
- [governanceSchedule](https://learn.microsoft.com/graph/api/resources/governanceschedule?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupResource](https://learn.microsoft.com/graph/api/resources/groupresource?view=graph-rest-1.0)
