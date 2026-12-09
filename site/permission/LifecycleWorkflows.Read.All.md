# LifecycleWorkflows.Read.All

> Allows the app to list and read all workflows, tasks and related lifecycle workflows resources on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all lifecycle workflows resources
- Description: Allows the app to list and read all workflows, tasks and related lifecycle workflows resources without a signed-in user.
- ID: 7c67316a-232a-4b84-be22-cea2c0906404
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all lifecycle workflows resources
- Description: Allows the app to list and read all workflows, tasks and related lifecycle workflows resources on behalf of the signed-in user.
- ID: 9bcb9916-765a-42af-bf77-02282e26b01a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (46)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/workflows/{id}/` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/insights/topTasksProcessedSummary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTopIdentityGovernanceLifecycleWorkflowInsightTaskProcessedSummary, Invoke-MgBetaTopIdentityGovernanceLifecycleWorkflowInsightTaskProcessedSummary |
| GET | `/identityGovernance/lifecycleWorkflows/insights/topWorkflowsProcessedSummary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTopIdentityGovernanceLifecycleWorkflowInsightWorkflowProcessedSummary, Invoke-MgBetaTopIdentityGovernanceLifecycleWorkflowInsightWorkflowProcessedSummary |
| GET | `/identityGovernance/lifecycleWorkflows/insights/workflowsProcessedByCategory(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgGraphIdentityGovernanceLifecycleWorkflowInsight, Invoke-MgBetaGraphIdentityGovernanceLifecycleWorkflowInsight |
| GET | `/identityGovernance/lifecycleWorkflows/insights/workflowsProcessedSummary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgWorkflowIdentityGovernanceLifecycleWorkflowInsightProcessedSummary, Invoke-MgBetaWorkflowIdentityGovernanceLifecycleWorkflowInsightProcessedSummary |
| GET | `/identityGovernance/lifecycleWorkflows/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowSetting, Get-MgBetaIdentityGovernanceLifecycleWorkflowSetting |
| GET | `/identityGovernance/lifecycleWorkflows/taskDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTaskDefinition, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskDefinition |
| GET | `/identityGovernance/lifecycleWorkflows/taskDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTaskDefinition, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskDefinition |
| GET | `/identityGovernance/lifecycleWorkflows/workflows` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewscope` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) |  |
| GET | `/identitygovernance/lifecycleworkflows/workflows({id})/previewtaskfailures` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.ReadBasic.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| GET | `/identitygovernance/lifecycleWorkflows/workflows/{id}/executionScope` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowExecutionScope, Get-MgBetaIdentityGovernanceLifecycleWorkflowExecutionScope |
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
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/summary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowTaskReport, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowTaskReport |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/tasks/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowTask |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/tasks/{id}/taskprocessingresults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/userProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowUserProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/userProcessingResults/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowUserProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowUserProcessingResultTaskProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/userprocessingresults/summary(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Reports.Read.All (Application) | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowUserProcessingResult, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersion, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersion |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/versions/{id}/tasks` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/versions/{id}/tasks/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-Workflow.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowVersionTask, Get-MgBetaIdentityGovernanceLifecycleWorkflowVersionTask |
| GET | `/identityGovernance/lifecycleWorkflows/workflowTemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTemplate, Get-MgBetaIdentityGovernanceLifecycleWorkflowTemplate |
| GET | `/identityGovernance/lifecycleWorkflows/workflowTemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTemplate, Get-MgBetaIdentityGovernanceLifecycleWorkflowTemplate |

## Data it exposes

- [deletedItemContainer](https://learn.microsoft.com/graph/api/resources/deleteditemcontainer?view=graph-rest-1.0)
- [customTaskExtension](https://learn.microsoft.com/graph/api/resources/identitygovernance-customtaskextension?view=graph-rest-1.0)
- [insights](https://learn.microsoft.com/graph/api/resources/identitygovernance-insights?view=graph-rest-1.0)
- [lifecycleManagementSettings](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclemanagementsettings?view=graph-rest-1.0)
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
- [workflowTemplate](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowtemplate?view=graph-rest-1.0)
- [workflowVersion](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowversion?view=graph-rest-1.0)
