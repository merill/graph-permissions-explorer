# LifecycleWorkflows.ReadWrite.All

> Allows the app to create, update, list, read and delete all workflows, tasks and related lifecycle workflows resources on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all lifecycle workflows resources
- Description: Allows the app to create, update, list, read and delete all workflows, tasks and related lifecycle workflows resources without a signed-in user.
- ID: 5c505cf4-8424-4b8e-aa14-ee06e3bb23e3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all lifecycle workflows resources
- Description: Allows the app to create, update, list, read and delete all workflows, tasks and related lifecycle workflows resources on behalf of the signed-in user.
- ID: 84b9d731-7db8-4454-8c90-fd9e95350179
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (64)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| POST | `/identityGovernance/lifecycleWorkflows/customTaskExtensions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.ReadWrite.All (Application) | New-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, New-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| PATCH | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.ReadWrite.All (Application) | Update-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Update-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| DELETE | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.ReadWrite.All (Application) | Remove-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Remove-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| DELETE | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Remove-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Remove-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/restore` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Restore-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Restore-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/insights/topTasksProcessedSummary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application), LifecycleWorkflows-Reports.Read.All (Delegated) | Invoke-MgTopIdentityGovernanceLifecycleWorkflowInsightTaskProcessedSummary, Invoke-MgBetaTopIdentityGovernanceLifecycleWorkflowInsightTaskProcessedSummary |
| GET | `/identityGovernance/lifecycleWorkflows/insights/topWorkflowsProcessedSummary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application), LifecycleWorkflows-Reports.Read.All (Delegated) | Invoke-MgTopIdentityGovernanceLifecycleWorkflowInsightWorkflowProcessedSummary, Invoke-MgBetaTopIdentityGovernanceLifecycleWorkflowInsightWorkflowProcessedSummary |
| GET | `/identityGovernance/lifecycleWorkflows/insights/workflowsProcessedByCategory(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application), LifecycleWorkflows-Reports.Read.All (Delegated) | Invoke-MgGraphIdentityGovernanceLifecycleWorkflowInsight, Invoke-MgBetaGraphIdentityGovernanceLifecycleWorkflowInsight |
| GET | `/identityGovernance/lifecycleWorkflows/insights/workflowsProcessedSummary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application), LifecycleWorkflows-Reports.Read.All (Delegated) | Invoke-MgWorkflowIdentityGovernanceLifecycleWorkflowInsightProcessedSummary, Invoke-MgBetaWorkflowIdentityGovernanceLifecycleWorkflowInsightProcessedSummary |
| GET | `/identityGovernance/lifecycleWorkflows/settings` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowSetting, Get-MgBetaIdentityGovernanceLifecycleWorkflowSetting |
| PATCH | `/identityGovernance/lifecycleWorkflows/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityGovernanceLifecycleWorkflowSetting, Update-MgBetaIdentityGovernanceLifecycleWorkflowSetting |
| GET | `/identityGovernance/lifecycleWorkflows/taskDefinitions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTaskDefinition, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskDefinition |
| GET | `/identityGovernance/lifecycleWorkflows/taskDefinitions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTaskDefinition, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskDefinition |
| GET | `/identityGovernance/lifecycleWorkflows/workflows` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/workflows` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | New-MgIdentityGovernanceLifecycleWorkflow, New-MgBetaIdentityGovernanceLifecycleWorkflow |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewscope` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) |  |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewtaskfailures` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) |  |
| POST | `/identitygovernance/lifecycleworkflows/workflows({id})/previewworkflow` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| PATCH | `/identityGovernance/lifecycleWorkflows/workflows/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Update-MgIdentityGovernanceLifecycleWorkflow, Update-MgBetaIdentityGovernanceLifecycleWorkflow |
| DELETE | `/identityGovernance/lifecycleWorkflows/workflows/{id}/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Remove-MgIdentityGovernanceLifecycleWorkflow, Remove-MgBetaIdentityGovernanceLifecycleWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activate` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Activate (Application) | Initialize-MgIdentityGovernanceLifecycleWorkflow, Initialize-MgBetaIdentityGovernanceLifecycleWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activateAndWait` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Activate (Application) | Initialize-MgIdentityGovernanceLifecycleWorkflowAndWait, Initialize-MgBetaIdentityGovernanceLifecycleWorkflowAndWait |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activatewithscope` | beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Activate (Application) | Initialize-MgBetaIdentityGovernanceLifecycleWorkflowWithScope |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/cancelProcessing` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Stop-MgIdentityGovernanceLifecycleWorkflowProcessing, Stop-MgBetaIdentityGovernanceLifecycleWorkflowProcessing |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/createNewVersion` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | New-MgIdentityGovernanceLifecycleWorkflowNewVersion, New-MgBetaIdentityGovernanceLifecycleWorkflowNewVersion |
| GET | `/identitygovernance/lifecycleWorkflows/workflows/{id}/executionScope` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowExecutionScope, Get-MgBetaIdentityGovernanceLifecycleWorkflowExecutionScope |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/previewTaskFailures` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Invoke-MgPreviewIdentityGovernanceLifecycleWorkflowTaskFailure, Invoke-MgBetaPreviewIdentityGovernanceLifecycleWorkflowTaskFailure |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/previewWorkflow` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Invoke-MgPreviewIdentityGovernanceLifecycleWorkflow, Invoke-MgBetaPreviewIdentityGovernanceLifecycleWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRun, Get-MgBetaIdentityGovernanceLifecycleWorkflowRun |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRun, Get-MgBetaIdentityGovernanceLifecycleWorkflowRun |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/subjectProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/subjectProcessingResults/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/runs/{id}/subjectprocessingresults/{id}/taskprocessingresults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResultTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/subjectProcessingResults/summary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRunTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/userProcessingResults/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRunUserProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/userProcessingResults/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRunUserProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/userProcessingResults/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowRunUserProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunUserProcessingResultTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/summary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowRun, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowRun |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/subjectprocessingresults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowSubjectProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowSubjectProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/subjectprocessingresults/{id}/taskprocessingresults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowSubjectProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowSubjectProcessingResultTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTaskReport, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskReport |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/{id}/subjectProcessingResults` | beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/{id}/subjectProcessingResults/{id}` | beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTaskReportTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskReportTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/summary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application), LifecycleWorkflows-Reports.Read.All (Delegated) | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowTaskReport, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowTaskReport |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| PATCH | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadWrite.All (Application) | Update-MgIdentityGovernanceLifecycleWorkflowTask, Update-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/tasks/{id}/taskprocessingresults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskProcessingResult |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks/{id}/taskProcessingResults/{id}/resume` | v1.0, beta | Application, Delegated | Application, Delegated |  | Resume-MgIdentityGovernanceLifecycleWorkflowTaskProcessingResult, Resume-MgBetaIdentityGovernanceLifecycleWorkflowTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/userProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowUserProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/userProcessingResults/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowUserProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowUserProcessingResultTaskProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/userprocessingresults/summary(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowUserProcessingResult, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}/tasks` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/versions/{id}/tasks/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |
| GET | `/identityGovernance/lifecycleWorkflows/workflowTemplates` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTemplate, Get-MgBetaIdentityGovernanceLifecycleWorkflowTemplate |
| GET | `/identityGovernance/lifecycleWorkflows/workflowTemplates/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTemplate, Get-MgBetaIdentityGovernanceLifecycleWorkflowTemplate |

## Data it exposes

- [customExtensionAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionauthenticationconfiguration?view=graph-rest-1.0)
- [customExtensionCalloutResponse](https://learn.microsoft.com/graph/api/resources/customextensioncalloutresponse?view=graph-rest-1.0)
- [customExtensionClientConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionclientconfiguration?view=graph-rest-1.0)
- [customExtensionEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionendpointconfiguration?view=graph-rest-1.0)
- [deletedItemContainer](https://learn.microsoft.com/graph/api/resources/deleteditemcontainer?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [emailSettings](https://learn.microsoft.com/graph/api/resources/emailsettings?view=graph-rest-1.0)
- [awaitedWorkflowProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-awaitedworkflowprocessingresult?view=graph-rest-1.0)
- [cancelRunsScope](https://learn.microsoft.com/graph/api/resources/identitygovernance-cancelrunsscope?view=graph-rest-1.0)
- [cancelScope](https://learn.microsoft.com/graph/api/resources/identitygovernance-cancelscope?view=graph-rest-1.0)
- [customTaskExtension](https://learn.microsoft.com/graph/api/resources/identitygovernance-customtaskextension?view=graph-rest-1.0)
- [customTaskExtensionCallbackConfiguration](https://learn.microsoft.com/graph/api/resources/identitygovernance-customtaskextensioncallbackconfiguration?view=graph-rest-1.0)
- [customTaskExtensionCallbackData](https://learn.microsoft.com/graph/api/resources/identitygovernance-customtaskextensioncallbackdata?view=graph-rest-1.0)
- [identitygovernance-deleteditemcontainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-deleteditemcontainer?view=graph-rest-1.0)
- [insights](https://learn.microsoft.com/graph/api/resources/identitygovernance-insights?view=graph-rest-1.0)
- [lifecycleManagementSettings](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclemanagementsettings?view=graph-rest-1.0)
- [previewFailedTask](https://learn.microsoft.com/graph/api/resources/identitygovernance-previewfailedtask?view=graph-rest-1.0)
- [run](https://learn.microsoft.com/graph/api/resources/identitygovernance-run?view=graph-rest-1.0)
- [runSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-runsummary?view=graph-rest-1.0)
- [subjectProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-subjectprocessingresult?view=graph-rest-1.0)
- [subjectSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-subjectsummary?view=graph-rest-1.0)
- [identitygovernance-task](https://learn.microsoft.com/graph/api/resources/identitygovernance-task?view=graph-rest-1.0)
- [taskDefinition](https://learn.microsoft.com/graph/api/resources/identitygovernance-taskdefinition?view=graph-rest-1.0)
- [taskProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-taskprocessingresult?view=graph-rest-1.0)
- [taskReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-taskreport?view=graph-rest-1.0)
- [taskReportSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-taskreportsummary?view=graph-rest-1.0)
- [timeBasedAttributeTrigger](https://learn.microsoft.com/graph/api/resources/identitygovernance-timebasedattributetrigger?view=graph-rest-1.0)
- [topTasksInsightsSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-toptasksinsightssummary?view=graph-rest-1.0)
- [topWorkflowsInsightsSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-topworkflowsinsightssummary?view=graph-rest-1.0)
- [triggerAndScopeBasedConditions](https://learn.microsoft.com/graph/api/resources/identitygovernance-triggerandscopebasedconditions?view=graph-rest-1.0)
- [userProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-userprocessingresult?view=graph-rest-1.0)
- [workflow](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflow?view=graph-rest-1.0)
- [workflowExecutionConditions](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowexecutionconditions?view=graph-rest-1.0)
- [workflowsInsightsByCategory](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowsinsightsbycategory?view=graph-rest-1.0)
- [workflowsInsightsSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowsinsightssummary?view=graph-rest-1.0)
- [workflowSubject](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowsubject?view=graph-rest-1.0)
- [workflowTemplate](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowtemplate?view=graph-rest-1.0)
- [workflowVersion](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowversion?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
