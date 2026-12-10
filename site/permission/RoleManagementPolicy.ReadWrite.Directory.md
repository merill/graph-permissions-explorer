# RoleManagementPolicy.ReadWrite.Directory

> Allows the app to read, update, and delete policies for privileged role-based access control (RBAC) assignments of your company's directory, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RoleManagementPolicy.ReadWrite.Directory.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read, update, and delete all policies for privileged role assignments of your company's directory
- Description: Allows the app to read, update, and delete policies for privileged role-based access control (RBAC) assignments of your company's directory, without a signed-in user.
- ID: 31e08e0a-d3f7-4ca2-ac39-7343fb83e8ad
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read, update, and delete all policies for privileged role assignments of your company's directory
- Description: Allows the app to read, update, and delete policies for privileged role-based access control (RBAC) assignments of your company's directory, on behalf of the signed-in user.
- ID: 1ff1be21-34eb-448c-9ac9-ce1f506b2a68
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/roleManagementPolicies?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| PATCH | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application) | Update-MgPolicyRoleManagementPolicy, Update-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}/effectiveRules` | beta | Delegated |  | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgBetaPolicyRoleManagementPolicyEffectiveRule |
| GET | `/policies/roleManagementPolicies/{id}/rules` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.Read.Directory (Application) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| PATCH | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated | Delegated | RoleManagement.ReadWrite.Directory (Application) | Update-MgPolicyRoleManagementPolicyRule, Update-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicyAssignments?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/policies/roleManagementPolicyAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |

## Data it exposes

- [approvalSettings](https://learn.microsoft.com/graph/api/resources/approvalsettings?view=graph-rest-1.0)
- [roleManagementCustomCalloutExtension](https://learn.microsoft.com/graph/api/resources/rolemanagementcustomcalloutextension?view=graph-rest-1.0)
- [unifiedRoleManagementPolicy](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicy?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyApprovalRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyapprovalrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyAssignment](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyassignment?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyAuthenticationContextRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyauthenticationcontextrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyCustomExtensionRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicycustomextensionrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyEnablementRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyenablementrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyExpirationRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyexpirationrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyNotificationRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicynotificationrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyRuleTarget](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyruletarget?view=graph-rest-1.0)
