# RoleManagementPolicy.ReadWrite.AzureADGroup

> Allows the app to read, update, and delete policies in Privileged Identity Management for Groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RoleManagementPolicy.ReadWrite.AzureADGroup.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read, update, and delete all policies in PIM for Groups
- Description: Allows the app to read, update, and delete policies in Privileged Identity Management for Groups, without a signed-in user.
- ID: b38dcc4d-a239-4ed6-aa84-6c65b284f97c
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read, update, and delete all policies in PIM for Groups
- Description: Allows the app to read, update, and delete policies in Privileged Identity Management for Groups, on behalf of the signed-in user.
- ID: 0da165c7-3f15-4236-b733-c0b0f6abe41d
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/roleManagementPolicies?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| PATCH | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application), RoleManagementPolicy.ReadWrite.Directory (Delegated) | Update-MgPolicyRoleManagementPolicy, Update-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}/rules` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| PATCH | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application), RoleManagementPolicy.ReadWrite.Directory (Delegated) | Update-MgPolicyRoleManagementPolicyRule, Update-MgBetaPolicyRoleManagementPolicyRule |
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
