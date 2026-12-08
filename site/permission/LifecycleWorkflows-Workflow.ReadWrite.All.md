# LifecycleWorkflows-Workflow.ReadWrite.All

> Allows the app to create, update, list, read and delete all workflows and tasks in lifecycle workflows on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows-Workflow.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all workflows in Lifecycle workflows
- Description: Allows the app to create, update, list, read and delete all workflows and tasks in lifecycle workflows without a signed-in user.
- ID: 94c88098-1d9d-4c42-a356-4d5a95312554
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all workflows in Lifecycle workflows
- Description: Allows the app to create, update, list, read and delete all workflows and tasks in lifecycle workflows on behalf of a signed-in user.
- ID: 29e49f0c-a053-4cc5-a4b1-7da0c8c1e643
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (27)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| DELETE | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Remove-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  | Restore-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Restore-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/workflows` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/workflows` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernanceLifecycleWorkflow, New-MgBetaIdentityGovernanceLifecycleWorkflow |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewscope` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) |  |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewtaskfailures` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) |  |
| POST | `/identitygovernance/lifecycleworkflows/workflows({id})/previewworkflow` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| PATCH | `/identityGovernance/lifecycleWorkflows/workflows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityGovernanceLifecycleWorkflow, Update-MgBetaIdentityGovernanceLifecycleWorkflow |
| DELETE | `/identityGovernance/lifecycleWorkflows/workflows/{id}/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityGovernanceLifecycleWorkflow, Remove-MgBetaIdentityGovernanceLifecycleWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activate` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Activate (Application) | Initialize-MgIdentityGovernanceLifecycleWorkflow, Initialize-MgBetaIdentityGovernanceLifecycleWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activateAndWait` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Activate (Application) | Initialize-MgIdentityGovernanceLifecycleWorkflowAndWait, Initialize-MgBetaIdentityGovernanceLifecycleWorkflowAndWait |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activatewithscope` | beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Activate (Application) | Initialize-MgBetaIdentityGovernanceLifecycleWorkflowWithScope |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/cancelProcessing` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgIdentityGovernanceLifecycleWorkflowProcessing, Stop-MgBetaIdentityGovernanceLifecycleWorkflowProcessing |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/createNewVersion` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernanceLifecycleWorkflowNewVersion, New-MgBetaIdentityGovernanceLifecycleWorkflowNewVersion |
| GET | `/identitygovernance/lifecycleWorkflows/workflows/{id}/executionScope` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowExecutionScope, Get-MgBetaIdentityGovernanceLifecycleWorkflowExecutionScope |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/previewTaskFailures` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgPreviewIdentityGovernanceLifecycleWorkflowTaskFailure, Invoke-MgBetaPreviewIdentityGovernanceLifecycleWorkflowTaskFailure |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/previewWorkflow` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgPreviewIdentityGovernanceLifecycleWorkflow, Invoke-MgBetaPreviewIdentityGovernanceLifecycleWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| PATCH | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityGovernanceLifecycleWorkflowTask, Update-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}/tasks` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/versions/{id}/tasks/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |

## Data it exposes

- [deletedItemContainer](https://learn.microsoft.com/graph/api/resources/deleteditemcontainer?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [awaitedWorkflowProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-awaitedworkflowprocessingresult?view=graph-rest-1.0)
- [cancelRunsScope](https://learn.microsoft.com/graph/api/resources/identitygovernance-cancelrunsscope?view=graph-rest-1.0)
- [cancelScope](https://learn.microsoft.com/graph/api/resources/identitygovernance-cancelscope?view=graph-rest-1.0)
- [identitygovernance-deleteditemcontainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-deleteditemcontainer?view=graph-rest-1.0)
- [previewFailedTask](https://learn.microsoft.com/graph/api/resources/identitygovernance-previewfailedtask?view=graph-rest-1.0)
- [run](https://learn.microsoft.com/graph/api/resources/identitygovernance-run?view=graph-rest-1.0)
- [identitygovernance-task](https://learn.microsoft.com/graph/api/resources/identitygovernance-task?view=graph-rest-1.0)
- [taskProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-taskprocessingresult?view=graph-rest-1.0)
- [timeBasedAttributeTrigger](https://learn.microsoft.com/graph/api/resources/identitygovernance-timebasedattributetrigger?view=graph-rest-1.0)
- [triggerAndScopeBasedConditions](https://learn.microsoft.com/graph/api/resources/identitygovernance-triggerandscopebasedconditions?view=graph-rest-1.0)
- [userProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-userprocessingresult?view=graph-rest-1.0)
- [workflow](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflow?view=graph-rest-1.0)
- [workflowExecutionConditions](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowexecutionconditions?view=graph-rest-1.0)
- [workflowSubject](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowsubject?view=graph-rest-1.0)
- [workflowVersion](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowversion?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
