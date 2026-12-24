# LifecyclePolicies-AgentId.ReadWrite.All

> Allows the app to read, create, update and delete identity lifecycle policies for agent identities that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/LifecyclePolicies-AgentId.ReadWrite.All.html
Last changed: 2026-12-17 (4 APIs added)
Data checked: 2026-12-24

## Permission types

### Application

- Display name: Read and write identity lifecycle policies for agent identities
- Description: Allows the app to read, create, update and delete identity lifecycle policies for agent identities in the organization, without a signed-in user.
- ID: 00d1c504-8dc7-461b-8a0b-dc15c8f1bd5a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write identity lifecycle policies for agent identities
- Description: Allows the app to read, create, update and delete identity lifecycle policies for agent identities that the signed-in user has access to in the organization.
- ID: f2292ca5-46fc-4195-9b4d-16491bf9bf7f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (24)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) |  |
| GET | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}` | v1.0 | Application, Delegated |  | LifecyclePolicies-Guests.Read.All (Application) |  |
| DELETE | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}/microsoft.graph.identityGovernance.restore` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityGovernance/lifecycleWorkflows/deletedItems/lifecyclePolicies/{id}/restore` | beta | Application, Delegated | Application, Delegated |  | Restore-MgBetaIdentityGovernanceLifecycleWorkflowDeletedItemLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| POST | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| PATCH | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/{id}/actionHistory/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/impact(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | LifecyclePolicies-Guests.Read.All (Application) | Invoke-MgBetaImpactIdentityGovernanceLifecycleWorkflowLifecyclePolicy |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReport |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/report/subjects` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyReportSubject |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/rules` | beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyRule |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/rules/{id}` | beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyRule |
| PATCH | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicies/{id}/versions` | v1.0 | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.agentIdentityLifecyclePolicy/getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identitygovernance/lifecycleworkflows/lifecyclePolicies/microsoft.graph.identityGovernance.agentIdentityLifecyclePolicy/microsoft.graph.identityGovernance.getActionHistory` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations` | beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |
| GET | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations/{id}` | v1.0, beta | Application, Delegated |  | LifecyclePolicies-AgentId.Read.All (Application) | Get-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |
| PATCH | `/identityGovernance/lifecycleWorkflows/lifecyclePolicyPriorityConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicyPriorityConfiguration |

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
- [periodicAttestationRule](https://learn.microsoft.com/graph/api/resources/identitygovernance-periodicattestationrule?view=graph-rest-1.0)
- [subjectSet](https://learn.microsoft.com/graph/api/resources/subjectset?view=graph-rest-1.0)
