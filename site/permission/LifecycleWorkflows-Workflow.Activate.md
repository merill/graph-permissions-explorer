# LifecycleWorkflows-Workflow.Activate

> Allows the app to run workflows on-demand on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows-Workflow.Activate.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Run workflows on-demand in Lifecycle workflows
- Description: Allows the app run workflows on-demand without a signed-in user.
- ID: 3a87a643-13d2-47aa-8d6a-b0a8377cb03b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Run workflows on-demand in Lifecycle workflows
- Description: Allows the app to run workflows on-demand on behalf of a signed-in user.
- ID: df1c25b3-072c-45cd-8403-c63441e4cca1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Initialize-MgIdentityGovernanceLifecycleWorkflow, Initialize-MgBetaIdentityGovernanceLifecycleWorkflow |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activateAndWait` | v1.0, beta | Application, Delegated | Application, Delegated |  | Initialize-MgIdentityGovernanceLifecycleWorkflowAndWait, Initialize-MgBetaIdentityGovernanceLifecycleWorkflowAndWait |
| POST | `/identityGovernance/lifecycleWorkflows/workflows/{id}/activatewithscope` | beta | Application, Delegated | Application, Delegated |  | Initialize-MgBetaIdentityGovernanceLifecycleWorkflowWithScope |

## Data it exposes

- [awaitedWorkflowProcessingResult](https://learn.microsoft.com/graph/api/resources/identitygovernance-awaitedworkflowprocessingresult?view=graph-rest-1.0)
- [workflow](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflow?view=graph-rest-1.0)
- [workflowSubject](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflowsubject?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
