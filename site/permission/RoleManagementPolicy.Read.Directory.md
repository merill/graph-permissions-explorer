# RoleManagementPolicy.Read.Directory

> Allows the app to read policies for privileged role-based access control (RBAC) assignments of your company's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RoleManagementPolicy.Read.Directory.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all policies for privileged role assignments of your company's directory
- Description: Allows the app to read policies for privileged role-based access control (RBAC) assignments of your company's directory, without a signed-in user.
- ID: fdc4c997-9942-4479-bfcb-75a36d1138df
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all policies for privileged role assignments of your company's directory
- Description: Allows the app to read policies for privileged role-based access control (RBAC) assignments of your company's directory, on behalf of the signed-in user.
- ID: 3de2cdbe-0ff5-47d5-bdee-7f45b4749ead
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/roleManagementPolicies?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.Read.Directory (Application) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.Read.Directory (Application) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}/effectiveRules` | beta | Delegated | Delegated |  | Get-MgBetaPolicyRoleManagementPolicyEffectiveRule |
| GET | `/policies/roleManagementPolicies/{id}/rules` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.Read.Directory (Application) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.Read.Directory (Application) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicyAssignments?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.Read.All (Application) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/policies/roleManagementPolicyAssignments/{id}` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.Read.All (Application) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |

## Data it exposes

- [unifiedRoleManagementPolicy](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicy?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyApprovalRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyapprovalrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyAssignment](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyassignment?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyAuthenticationContextRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyauthenticationcontextrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyCustomExtensionRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicycustomextensionrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyEnablementRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyenablementrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyExpirationRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyexpirationrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyNotificationRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicynotificationrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyrule?view=graph-rest-1.0)
