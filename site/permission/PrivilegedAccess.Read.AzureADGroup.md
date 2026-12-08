# PrivilegedAccess.Read.AzureADGroup

> Allows the app to read time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAccess.Read.AzureADGroup.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read privileged access to Azure AD groups
- Description: Allows the app to read time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD groups in your organization, without a signed-in user.
- ID: 01e37dc9-c035-40bd-b438-b2879c4870a6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read privileged access to Azure AD groups
- Description: Allows the app to read time-based assignment and just-in-time elevation (including scheduled elevation) of Azure AD groups, on behalf of the signed-in user.
- ID: d329c81c-20ad-4772-abf9-3f6fdb7e5988
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (19)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/privilegedAccess/group/resources` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupResource, Get-MgBetaIdentityGovernancePrivilegedAccessGroupResource |
| GET | `/identityGovernance/privilegedAccess/group/resources/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessGroupResource, Get-MgBetaIdentityGovernancePrivilegedAccessGroupResource |
| GET | `/privilegedAccess/azureResources/resources` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignmentRequests` | beta | Application |  | PrivilegedAccess.Read.AzureAD (Application) |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleAssignments/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleDefinitions/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/resources/{id}/roleSettings` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignmentRequests?$filter=resourceId+eq+'{id}'` | beta | Application |  | PrivilegedAccess.Read.AzureAD (Application) |  |
| GET | `/privilegedAccess/azureResources/roleAssignmentRequests/{id}` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments/{id}?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleAssignments/export?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleDefinitions?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleDefinitions/{id}?$filter=resourceId+eq+'{id}'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleSettings?$filter=resourceId+eq+'<resourceId>'` | beta | Application |  |  |  |
| GET | `/privilegedAccess/azureResources/roleSettings/{id}` | beta | Application |  |  |  |

## Data it exposes

- [governanceresource](https://learn.microsoft.com/graph/api/resources/governanceresource?view=graph-rest-1.0)
- [governanceroleassignment](https://learn.microsoft.com/graph/api/resources/governanceroleassignment?view=graph-rest-1.0)
- [governanceroleassignmentrequest](https://learn.microsoft.com/graph/api/resources/governanceroleassignmentrequest?view=graph-rest-1.0)
- [governanceroledefinition](https://learn.microsoft.com/graph/api/resources/governanceroledefinition?view=graph-rest-1.0)
- [governancerolesetting](https://learn.microsoft.com/graph/api/resources/governancerolesetting?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupResource](https://learn.microsoft.com/graph/api/resources/groupresource?view=graph-rest-1.0)
