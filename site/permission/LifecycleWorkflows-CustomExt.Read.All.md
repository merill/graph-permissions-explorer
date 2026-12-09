# LifecycleWorkflows-CustomExt.Read.All

> Allows the app to read all Lifecycle workflows custom task extensions on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows-CustomExt.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all Lifecycle workflows custom task extensionss
- Description: Allows the app to read all Lifecycle workflows custom task extensions without a signed-in user.
- ID: 2cb19e7d-9012-40bf-9a22-69fc776af8b0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Lifecycle workflows custom task extensions
- Description: Allows the app to read all Lifecycle workflows custom task extensions on behalf of a signed-in user.
- ID: 2973a298-1d69-4f87-8d30-7025f0ec19d7
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |

## Data it exposes

- [customTaskExtension](https://learn.microsoft.com/graph/api/resources/identitygovernance-customtaskextension?view=graph-rest-1.0)
