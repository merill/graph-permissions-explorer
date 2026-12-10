# Policy.ReadWrite.PermissionGrant

> Allows the app to manage policies related to consent and permission grants for applications, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.PermissionGrant.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Manage consent and permission grant policies
- Description: Allows the app to manage policies related to consent and permission grants for applications, without a signed-in user.
- ID: a402ca1c-2696-4531-972d-6e5ee4aa11ea
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Manage consent and permission grant policies
- Description: Allows the app to manage policies related to consent and permission grants for applications, on behalf of the signed-in user.
- ID: 2672f8bb-fd5e-42e0-85e1-ec764dd2614e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/permissionGrantPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyPermissionGrantPolicy, Get-MgBetaPolicyPermissionGrantPolicy |
| POST | `/policies/permissionGrantPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyPermissionGrantPolicy, New-MgBetaPolicyPermissionGrantPolicy |
| GET | `/policies/permissionGrantPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyPermissionGrantPolicy, Get-MgBetaPolicyPermissionGrantPolicy |
| PATCH | `/policies/permissionGrantPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyPermissionGrantPolicy, Update-MgBetaPolicyPermissionGrantPolicy |
| DELETE | `/policies/permissionGrantPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyPermissionGrantPolicy, Remove-MgBetaPolicyPermissionGrantPolicy |
| POST | `/policies/permissionGrantPolicies/{id}/excludes` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyPermissionGrantPolicyExclude, New-MgBetaPolicyPermissionGrantPolicyExclude |
| DELETE | `/policies/permissionGrantPolicies/{id}/excludes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyPermissionGrantPolicyExclude, Remove-MgBetaPolicyPermissionGrantPolicyExclude |
| POST | `/policies/permissionGrantPolicies/{id}/includes` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyPermissionGrantPolicyInclude, New-MgBetaPolicyPermissionGrantPolicyInclude |
| DELETE | `/policies/permissionGrantPolicies/{id}/includes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyPermissionGrantPolicyInclude, Remove-MgBetaPolicyPermissionGrantPolicyInclude |
| GET | `/policies/permissionGrantPreApprovalPolicies` | beta | Application, Delegated |  | Policy.Read.PermissionGrant (Application) | Get-MgBetaPolicyPermissionGrantPreApprovalPolicy |
| POST | `/policies/permissionGrantPreApprovalPolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaPolicyPermissionGrantPreApprovalPolicy |
| GET | `/policies/permissionGrantPreApprovalPolicies/{id}` | beta | Application, Delegated |  | Policy.Read.PermissionGrant (Application) | Get-MgBetaPolicyPermissionGrantPreApprovalPolicy |
| PATCH | `/policies/permissionGrantPreApprovalPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaPolicyPermissionGrantPreApprovalPolicy |
| DELETE | `/policies/permissionGrantPreApprovalPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaPolicyPermissionGrantPreApprovalPolicy |
| POST | `/servicePrincipals(appId='{id}')/delegatedPermissionClassifications` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/delegatedPermissionClassifications/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals/{id}/delegatedPermissionClassifications` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalDelegatedPermissionClassification, New-MgBetaServicePrincipalDelegatedPermissionClassification |
| DELETE | `/servicePrincipals/{id}/delegatedPermissionClassifications/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalDelegatedPermissionClassification, Remove-MgBetaServicePrincipalDelegatedPermissionClassification |
| GET | `/servicePrincipals/{id}/permissionGrantPreApprovalPolicies` | beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgBetaServicePrincipalPermissionGrantPreApprovalPolicy |
| DELETE | `/servicePrincipals/{id}/permissionGrantPreApprovalPolicies/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals/{id}/permissionGrantPreApprovalPolicies/$ref` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [permissionGrantConditionSet](https://learn.microsoft.com/graph/api/resources/permissiongrantconditionset?view=graph-rest-1.0)
- [permissionGrantPolicy](https://learn.microsoft.com/graph/api/resources/permissiongrantpolicy?view=graph-rest-1.0)
- [permissionGrantPreApprovalPolicy](https://learn.microsoft.com/graph/api/resources/permissiongrantpreapprovalpolicy?view=graph-rest-1.0)
- [preApprovalDetail](https://learn.microsoft.com/graph/api/resources/preapprovaldetail?view=graph-rest-1.0)
