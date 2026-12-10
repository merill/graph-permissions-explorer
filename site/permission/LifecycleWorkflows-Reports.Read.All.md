# LifecycleWorkflows-Reports.Read.All

> Allows the app to read all Lifecycle workflows reports on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows-Reports.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all Lifecycle workflows reports
- Description: Allows the app to read all Lifecycle workflows reports without a signed-in user.
- ID: fe615156-48b5-4c83-b613-e6e31a43c446
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Lifecycle workflows reports
- Description: Allows the app to read all Lifecycle workflows reports on behalf of a signed-in user.
- ID: 4d3d7f81-163f-426a-8432-5638d2e82083
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identitygovernance/lifecycleworkflows/insights/topTasksProcessedSummary(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTopIdentityGovernanceLifecycleWorkflowInsightTaskProcessedSummary, Invoke-MgBetaTopIdentityGovernanceLifecycleWorkflowInsightTaskProcessedSummary |
| GET | `/identitygovernance/lifecycleworkflows/insights/topWorkflowsProcessedSummary(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTopIdentityGovernanceLifecycleWorkflowInsightWorkflowProcessedSummary, Invoke-MgBetaTopIdentityGovernanceLifecycleWorkflowInsightWorkflowProcessedSummary |
| GET | `/identitygovernance/lifecycleworkflows/insights/workflowsProcessedByCategory(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgGraphIdentityGovernanceLifecycleWorkflowInsight, Invoke-MgBetaGraphIdentityGovernanceLifecycleWorkflowInsight |
| GET | `/identitygovernance/lifecycleworkflows/insights/workflowsProcessedSummary(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgWorkflowIdentityGovernanceLifecycleWorkflowInsightProcessedSummary, Invoke-MgBetaWorkflowIdentityGovernanceLifecycleWorkflowInsightProcessedSummary |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRun, Get-MgBetaIdentityGovernanceLifecycleWorkflowRun |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRun, Get-MgBetaIdentityGovernanceLifecycleWorkflowRun |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/subjectProcessingResults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/subjectProcessingResults/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/runs/{id}/subjectprocessingresults/{id}/taskprocessingresults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResultTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/subjectProcessingResults/summary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowRunSubjectProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRunTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/userProcessingResults/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRunUserProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/userProcessingResults/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRunUserProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/{id}/userProcessingResults/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowRunUserProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowRunUserProcessingResultTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/runs/summary(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowRun, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowRun |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/subjectprocessingresults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowSubjectProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowSubjectProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/subjectprocessingresults/{id}/taskprocessingresults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowSubjectProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowSubjectProcessingResultTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTaskReport, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskReport |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/{id}/subjectProcessingResults` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/{id}/subjectProcessingResults/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/taskReports/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTaskReportTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskReportTaskProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/taskreports/summary(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowTaskReport, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowTaskReport |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/tasks/{id}/taskprocessingresults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowTaskProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/userProcessingResults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowUserProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowUserProcessingResult |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}/userProcessingResults/{id}/taskProcessingResults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowUserProcessingResultTaskProcessingResult, Get-MgBetaIdentityGovernanceLifecycleWorkflowUserProcessingResultTaskProcessingResult |
| GET | `/identitygovernance/lifecycleworkflows/workflows/{id}/userprocessingresults/summary(startdatetime={id},enddatetime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgSummaryIdentityGovernanceLifecycleWorkflowUserProcessingResult, Invoke-MgBetaSummaryIdentityGovernanceLifecycleWorkflowUserProcessingResult |

## Data it exposes

- [run](https://learn.microsoft.com/graph/api/resources/identitygovernance-run?view=graph-rest-1.0)
- [runSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-runsummary?view=graph-rest-1.0)
- [subjectProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-subjectprocessingresult?view=graph-rest-1.0)
- [subjectSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-subjectsummary?view=graph-rest-1.0)
- [taskProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-taskprocessingresult?view=graph-rest-1.0)
- [taskReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-taskreport?view=graph-rest-1.0)
- [userProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-userprocessingresult?view=graph-rest-1.0)
- [workflow](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflow?view=graph-rest-1.0)
