# LifecycleWorkflows-Workflow.Read.All

> Allows the app to list and read all workflows and tasks on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows-Workflow.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all workflows in Lifecycle workflows
- Description: Allows the app to list and read all workflows and tasks without a signed-in user.
- ID: 03b0ad3e-fc2b-4ef1-b0ff-252e865cb608
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all workflows in Lifecycle workflows
- Description: Allows the app to list and read all workflows and tasks on behalf of a signed-in user.
- ID: 7fabe5bd-2e47-4e61-b924-327117024e18
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/workflows` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewscope` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewtaskfailures` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| GET | `/identitygovernance/lifecycleWorkflows/workflows/{id}/executionScope` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowExecutionScope, Get-MgBetaIdentityGovernanceLifecycleWorkflowExecutionScope |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}/tasks` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/versions/{id}/tasks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |

## Data it exposes

- [deletedItemContainer](https://learn.microsoft.com/graph/api/resources/deleteditemcontainer?view=graph-rest-1.0)
- [identitygovernance-task](https://learn.microsoft.com/graph/api/resources/identitygovernance-task?view=graph-rest-1.0)
- [timeBasedAttributeTrigger](https://learn.microsoft.com/graph/api/resources/identitygovernance-timebasedattributetrigger?view=graph-rest-1.0)
- [triggerAndScopeBasedConditions](https://learn.microsoft.com/graph/api/resources/identitygovernance-triggerandscopebasedconditions?view=graph-rest-1.0)
- [userProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-userprocessingresult?view=graph-rest-1.0)
- [workflow](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflow?view=graph-rest-1.0)
- [workflowExecutionConditions](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowexecutionconditions?view=graph-rest-1.0)
- [workflowVersion](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowversion?view=graph-rest-1.0)
