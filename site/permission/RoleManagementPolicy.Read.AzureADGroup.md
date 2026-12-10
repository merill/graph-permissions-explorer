# RoleManagementPolicy.Read.AzureADGroup

> Allows the app to read policies in Privileged Identity Management for Groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RoleManagementPolicy.Read.AzureADGroup.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all policies in PIM for Groups
- Description: Allows the app to read policies in Privileged Identity Management for Groups, without a signed-in user.
- ID: 69e67828-780e-47fd-b28c-7b27d14864e6
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all policies in PIM for Groups
- Description: Allows the app to read policies in Privileged Identity Management for Groups, on behalf of the signed-in user.
- ID: 7e26fdff-9cb1-4e56-bede-211fe0e420e8
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/roleManagementPolicies?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}/rules` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicyAssignments?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/policies/roleManagementPolicyAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |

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
