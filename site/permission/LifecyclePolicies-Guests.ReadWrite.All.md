# LifecyclePolicies-Guests.ReadWrite.All

> Allows the app to create, update, and delete identity lifecycle policies for external guests on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecyclePolicies-Guests.ReadWrite.All.html
Last changed: 2026-12-17 (4 APIs added)
Data checked: 2026-12-20

## Permission types

### Application

- Display name: Read and write identity lifecycle policies for external guests
- Description: Allows the app to create, update, and delete identity lifecycle policies for external guests in the organization, without a signed-in user.
- ID: c1f593ee-95ab-4ff0-9112-476cc8105f6d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write identity lifecycle policies for external guests
- Description: Allows the app to create, update, and delete identity lifecycle policies for external guests on behalf of the signed-in user.
- ID: d9ec82ed-63db-4905-b1b3-859b74d2bbf5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) |  |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}` | v1.0 | Application, Delegated |  | LifecyclePolicies-Guests.Read.All (Application) |  |
| DELETE | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.ReadWrite.All (Application) |  |
| POST | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}/microsoft.graph.identityGovernance.restore` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.ReadWrite.All (Application) |  |
| POST | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}/restore` | beta | Application, Delegated |  | LifecyclePolicies-AgentId.ReadWrite.All (Application) | Restore-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| POST | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.ReadWrite.All (Application) | New-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| PATCH | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.ReadWrite.All (Application) |  |
| DELETE | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.ReadWrite.All (Application) | Remove-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/impact(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | LifecyclePolicies-Guests.Read.All (Application) | Invoke-MgBetaImpactIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReport |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report/subjects` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReportSubject |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/rules` | beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyRule |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/versions` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.guestLifecyclePolicy/getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.guestLifecyclePolicy/microsoft.graph.identityGovernance.getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |
| PATCH | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.ReadWrite.All (Application) | Update-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |
| GET | `/users/{id}/lifecycle` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-Guests.Read.All (Application) |  |
| POST | `/users/{id}/microsoft.graph.identityGovernance.attest` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [agentIdentityLifecyclePolicy](https://learn.microsoft.com/graph/api/resources/identitygovernance-agentidentitylifecyclepolicy?view=graph-rest-1.0)
- [identitygovernance-deleteditemcontainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-deleteditemcontainer?view=graph-rest-1.0)
- [lifecyclePolicy](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicy?view=graph-rest-1.0)
- [lifecyclePolicyEnforcementAction](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyenforcementaction?view=graph-rest-1.0)
- [lifecyclePolicyImpactSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyimpactsummary?view=graph-rest-1.0)
- [lifecyclePolicyNotificationSettings](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicynotificationsettings?view=graph-rest-1.0)
- [lifecyclePolicyPriorityConfiguration](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicypriorityconfiguration?view=graph-rest-1.0)
- [lifecyclePolicyReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyreport?view=graph-rest-1.0)
- [lifecyclePolicyRule](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyrule?view=graph-rest-1.0)
- [lifecyclePolicySubjectReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicysubjectreport?view=graph-rest-1.0)
- [lifecycleWorkflowsContainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecycleworkflowscontainer?view=graph-rest-1.0)
- [subjectSet](https://learn.microsoft.com/graph/api/resources/subjectset?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
