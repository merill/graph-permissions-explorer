# LifecycleWorkflows-CustomExt.ReadWrite.All

> Allows the app to create, update, list, read and delete all Lifecycle workflows custom task extensions on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/LifecycleWorkflows-CustomExt.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all Lifecycle workflows custom task extensions
- Description: Allows the app to create, update, list, read and delete all Lifecycle workflows custom task extensions without a signed-in user.
- ID: 3351c766-bacc-4d93-94fa-f2c8b1986ee7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all Lifecycle workflows custom task extensions
- Description: Allows the app to create, update, list, read and delete all Lifecycle workflows custom task extensions on behalf of a signed-in user.
- ID: ef6bafb1-3019-4a22-a332-103aff92225f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| POST | `/identityGovernance/lifecycleWorkflows/customTaskExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, New-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| GET | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}` | v1.0, beta | Application, Delegated |  | LifecycleWorkflows-CustomExt.Read.All (Application) | Get-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Get-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| PATCH | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Update-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |
| DELETE | `/identityGovernance/lifecycleWorkflows/customTaskExtensions/{id}/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityGovernanceLifecycleWorkflowCustomTaskExtension, Remove-MgBetaIdentityGovernanceLifecycleWorkflowCustomTaskExtension |

## Data it exposes

- [customExtensionAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionauthenticationconfiguration?view=graph-rest-1.0)
- [customExtensionClientConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionclientconfiguration?view=graph-rest-1.0)
- [customExtensionEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionendpointconfiguration?view=graph-rest-1.0)
- [customTaskExtension](https://learn.microsoft.com/graph/api/resources/identitygovernance-customtaskextension?view=graph-rest-1.0)
- [customTaskExtensionCallbackConfiguration](https://learn.microsoft.com/graph/api/resources/identitygovernance-customtaskextensioncallbackconfiguration?view=graph-rest-1.0)
