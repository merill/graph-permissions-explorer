# LifecyclePolicies-Guests.Read.All

> Allows the app to read identity lifecycle policies for external guests on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecyclePolicies-Guests.Read.All.html
Last changed: 2026-12-17 (4 APIs added)
Data checked: 2026-12-18

## Permission types

### Application

- Display name: Read identity lifecycle policies for external guests
- Description: Allows the app to read identity lifecycle policies for external guests in the organization, without a signed-in user.
- ID: b5847c52-61b1-4d49-af78-317c35c0312b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity lifecycle policies for external guests
- Description: Allows the app to read identity lifecycle policies for external guests on behalf of the signed-in user.
- ID: 1bbb7916-b98a-449f-8ee4-c68bfcba5724
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) |  |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/impact(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaImpactIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReport |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report/subjects` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReportSubject |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/rules` | beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyRule |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/versions` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.guestLifecyclePolicy/getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.guestLifecyclePolicy/microsoft.graph.identityGovernance.getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |
| GET | `/users/{id}/lifecycle` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [identitygovernance-deleteditemcontainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-deleteditemcontainer?view=graph-rest-1.0)
- [lifecyclePolicy](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicy?view=graph-rest-1.0)
- [lifecyclePolicyImpactSummary](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyimpactsummary?view=graph-rest-1.0)
- [lifecyclePolicyPriorityConfiguration](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicypriorityconfiguration?view=graph-rest-1.0)
- [lifecyclePolicyReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyreport?view=graph-rest-1.0)
- [lifecyclePolicyRule](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicyrule?view=graph-rest-1.0)
- [lifecyclePolicySubjectReport](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecyclepolicysubjectreport?view=graph-rest-1.0)
- [lifecycleWorkflowsContainer](https://learn.microsoft.com/graph/api/resources/identitygovernance-lifecycleworkflowscontainer?view=graph-rest-1.0)
