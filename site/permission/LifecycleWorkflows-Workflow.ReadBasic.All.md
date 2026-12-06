# LifecycleWorkflows-Workflow.ReadBasic.All

> Allows the app to list all workflows on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows-Workflow.ReadBasic.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: List all workflows in Lifecycle workflows
- Description: Allows the app to list all workflows without a signed-in user.
- ID: 021ea6db-c06b-45c6-8c9c-c1cd9a37a483
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: List all workflows in Lifecycle workflows
- Description: Allows the app to list all workflows on behalf of a signed-in user.
- ID: 789c445d-433c-4575-a1fc-367a58a1bd4a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/workflows` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |
| GET | `/identityGovernance/lifecycleWorkflows/workflows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflow, Get-MgBetaIdentityGovernanceLifecycleWorkflow |

## Data it exposes

- [workflow](https://learn.microsoft.com/graph/api/resources/identitygovernance-workflow?view=graph-rest-1.0)
