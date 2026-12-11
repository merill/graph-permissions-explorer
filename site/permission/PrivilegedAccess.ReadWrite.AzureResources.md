# PrivilegedAccess.ReadWrite.AzureResources

> Allows the app to request and manage time-based assignment and just-in-time elevation of user privileges to manage Azure resources (like subscriptions, resource groups, storage, compute) on behalf of the signed-in users.

Source: https://graphpermissions.merill.net/permission/PrivilegedAccess.ReadWrite.AzureResources.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write privileged access to Azure resources
- Description: Allows the app to request and manage time-based assignment and just-in-time elevation of Azure resources (like your subscriptions, resource groups, storage, compute) in your organization, without a signed-in user.
- ID: 6f9d5abc-2db6-400b-a267-7de22a40fb87
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write privileged access to Azure resources
- Description: Allows the app to request and manage time-based assignment and just-in-time elevation of user privileges to manage Azure resources (like subscriptions, resource groups, storage, compute) on behalf of the signed-in users.
- ID: a84a9652-ffd3-496e-a991-22ba5529156a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (22)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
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
