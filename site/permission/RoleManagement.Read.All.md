# RoleManagement.Read.All

> Allows the app to read the role-based access control (RBAC) settings for all RBAC providers, on behalf of the signed-in user.  This includes reading role definitions and role assignments.

Source: https://graphpermissions.merill.net/permission/RoleManagement.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read role management data for all RBAC providers
- Description: Allows the app to read role-based access control (RBAC) settings for all RBAC providers without a signed-in user. This includes reading role definitions and role assignments.
- ID: c7fbd983-d9aa-4fa7-84b8-17382c103bc4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read role management data for all RBAC providers
- Description: Allows the app to read the role-based access control (RBAC) settings for all RBAC providers, on behalf of the signed-in user.  This includes reading role definitions and role assignments.
- ID: 48fec646-b2ba-4019-8681-8eb31435aded
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (50)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/roleManagementPolicies?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}/effectiveRules` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgBetaPolicyRoleManagementPolicyEffectiveRule |
| GET | `/policies/roleManagementPolicies/{id}/rules` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicyAssignments?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated | Application | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/policies/roleManagementPolicyAssignments/{id}` | v1.0, beta | Application, Delegated | Application | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/roleManagement/cloudPc/roleAssignments` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/defender/customAppScopes` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| GET | `/rolemanagement/defender/roleassignments` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| GET | `/rolemanagement/defender/roleassignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| GET | `/rolemanagement/defender/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| GET | `/rolemanagement/defender/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Defender (Application) |  |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/roleManagement/directory/resourceNamespaces` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespace |
| GET | `/roleManagement/directory/resourceNamespaces/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespace |
| GET | `/roleManagement/directory/resourceNamespaces/{id}/resourceActions` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespaceResourceAction |
| GET | `/roleManagement/directory/resourceNamespaces/{id}/resourceActions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespaceResourceAction |
| GET | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on=parameterValue)` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/rolemanagement/directory/roledefinitions` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition, Get-MgBetaRoleManagementDirectoryRoleDefinition |
| GET | `/rolemanagement/directory/roledefinitions/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition, Get-MgBetaRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilitySchedules` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleByCurrentUser |
| GET | `/rolemanagement/entitlementmanagement/roledefinitions` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleDefinition, Get-MgBetaRoleManagementEntitlementManagementRoleDefinition |
| GET | `/rolemanagement/entitlementmanagement/roledefinitions/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleDefinition, Get-MgBetaRoleManagementEntitlementManagementRoleDefinition |
| GET | `/roleManagement/exchange/customAppScopes` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeCustomAppScope |
| GET | `/roleManagement/exchange/customAppScopes/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeCustomAppScope |
| GET | `/rolemanagement/exchange/roleassignments` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roleassignments/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleAssignment |
| GET | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) |  |

## Data it exposes

- [customAppScope](https://learn.microsoft.com/graph/api/resources/customappscope?view=graph-rest-1.0)
- [unifiedRbacResourceAction](https://learn.microsoft.com/graph/api/resources/unifiedrbacresourceaction?view=graph-rest-1.0)
- [unifiedRbacResourceNamespace](https://learn.microsoft.com/graph/api/resources/unifiedrbacresourcenamespace?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentMultiple](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentmultiple?view=graph-rest-1.0)
- [unifiedRoleAssignmentSchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedule?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentscheduleinstance?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRoleEligibilitySchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityschedule?view=graph-rest-1.0)
- [unifiedRoleEligibilityScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityscheduleinstance?view=graph-rest-1.0)
- [unifiedRoleManagementPolicy](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicy?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyApprovalRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyapprovalrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyAssignment](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyassignment?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyAuthenticationContextRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyauthenticationcontextrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyCustomExtensionRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicycustomextensionrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyEnablementRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyenablementrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyExpirationRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyexpirationrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyNotificationRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicynotificationrule?view=graph-rest-1.0)
- [unifiedRoleManagementPolicyRule](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementpolicyrule?view=graph-rest-1.0)
