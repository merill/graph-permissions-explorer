# Policy.Read.PermissionGrant

> Allows the app to read policies related to consent and permission grants for applications, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.Read.PermissionGrant.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read consent and permission grant policies
- Description: Allows the app to read policies related to consent and permission grants for applications, without a signed-in user.
- ID: 9e640839-a198-48fb-8b9a-013fd6f6cbcd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read consent and permission grant policies
- Description: Allows the app to read policies related to consent and permission grants for applications, on behalf of the signed-in user.
- ID: 414de6ea-2d92-462f-b120-6e2a809a6d01
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/permissionGrantPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyPermissionGrantPolicy, Get-MgBetaPolicyPermissionGrantPolicy |
| GET | `/policies/permissionGrantPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyPermissionGrantPolicy, Get-MgBetaPolicyPermissionGrantPolicy |
| GET | `/policies/permissionGrantPolicies/{id}/excludes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyPermissionGrantPolicyExclude, Get-MgBetaPolicyPermissionGrantPolicyExclude |
| GET | `/policies/permissionGrantPolicies/{id}/includes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyPermissionGrantPolicyInclude, Get-MgBetaPolicyPermissionGrantPolicyInclude |
| GET | `/policies/permissionGrantPreApprovalPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyPermissionGrantPreApprovalPolicy |
| GET | `/policies/permissionGrantPreApprovalPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaPolicyPermissionGrantPreApprovalPolicy |
| GET | `/servicePrincipals/{id}/permissionGrantPreApprovalPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalPermissionGrantPreApprovalPolicy |

## Data it exposes

- [permissionGrantConditionSet](https://learn.microsoft.com/graph/api/resources/permissiongrantconditionset?view=graph-rest-1.0)
- [permissionGrantPolicy](https://learn.microsoft.com/graph/api/resources/permissiongrantpolicy?view=graph-rest-1.0)
- [permissionGrantPreApprovalPolicy](https://learn.microsoft.com/graph/api/resources/permissiongrantpreapprovalpolicy?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
