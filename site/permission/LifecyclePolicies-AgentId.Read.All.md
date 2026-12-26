# LifecyclePolicies-AgentId.Read.All

> Allows the app to read identity lifecycle policies for agent identities that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/LifecyclePolicies-AgentId.Read.All.html
Last changed: 2026-12-17 (4 APIs added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read identity lifecycle policies for agent identities
- Description: Allows the app to read identity lifecycle policies for agent identities in the organization, without a signed-in user.
- ID: 6343d63f-034f-45b5-832d-9f9d7632e182
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity lifecycle policies for agent identities
- Description: Allows the app to read identity lifecycle policies for agent identities that the signed-in user has access to in the organization.
- ID: 65857db0-62ac-4279-aa73-c2b5dab186f5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/impact(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | LifecyclePolicies-Guests.Read.All (Application) | Invoke-MgBetaImpactIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReport |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report/subjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReportSubject |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/rules` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyRule |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyRule |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/versions` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.agentIdentityLifecyclePolicy/getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.agentIdentityLifecyclePolicy/microsoft.graph.identityGovernance.getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |

## Data it exposes

- [identitygovernance-deleteditemcontainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-deleteditemcontainer?view=graph-rest-1.0)
- [lifecyclePolicy](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicy?view=graph-rest-1.0)
- [lifecyclePolicyImpactSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyimpactsummary?view=graph-rest-1.0)
- [lifecyclePolicyPriorityConfiguration](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicypriorityconfiguration?view=graph-rest-1.0)
- [lifecyclePolicyReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyreport?view=graph-rest-1.0)
- [lifecyclePolicyRule](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyrule?view=graph-rest-1.0)
- [lifecyclePolicySubjectReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicysubjectreport?view=graph-rest-1.0)
- [lifecycleWorkflowsContainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecycleworkflowscontainer?view=graph-rest-1.0)
