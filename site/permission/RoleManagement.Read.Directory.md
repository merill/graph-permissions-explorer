# RoleManagement.Read.Directory

> Allows the app to read the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user.  This includes reading directory role templates, directory roles and memberships.

Source: https://graphpermissions.merill.net/permission/RoleManagement.Read.Directory.html
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read all directory RBAC settings
- Description: Allows the app to read the role-based access control (RBAC) settings for your company's directory, without a signed-in user.  This includes reading directory role templates, directory roles and memberships.
- ID: 483bed4a-2ad3-4361-a73b-c83ccdbdc53c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read directory RBAC settings
- Description: Allows the app to read the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user.  This includes reading directory role templates, directory roles and memberships.
- ID: 741c54c3-0c1e-44a1-818b-3f97ab4e8c83
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (65)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/scopedRoleMembers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/administrativeUnits/{id}/scopedRoleMembers/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.administrativeUnit')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.application')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.appRoleAssignment')orisof('microsoft.graph.user')` | v1.0 | Delegated | Delegated |  | Get-MgDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.device')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.directoryRole')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.group')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.orgContact')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.servicePrincipal')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.user')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryRoles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| GET | `/directoryRoles(roleTemplateId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleByRoleTemplateId, Get-MgBetaDirectoryRoleByRoleTemplateId |
| GET | `/directoryRoles(roleTemplateId='{id}')/members` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoles(roleTemplateId='{id}')/scopedMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| GET | `/directoryRoles/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleMember, Get-MgBetaDirectoryRoleMember |
| GET | `/directoryroles/{id}/scopedMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleScopedMember, Get-MgBetaDirectoryRoleScopedMember |
| GET | `/directoryRoles/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleDelta, Get-MgBetaDirectoryRoleDelta |
| GET | `/directoryRoleTemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| GET | `/directoryRoleTemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| GET | `/policies/roleManagementPolicies?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated | Application | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated | Application | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}/effectiveRules` | beta | Application, Delegated | Application | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgBetaPolicyRoleManagementPolicyEffectiveRule |
| GET | `/policies/roleManagementPolicies/{id}/rules` | v1.0, beta | Application, Delegated | Application | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated | Application | RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicyAssignments?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/policies/roleManagementPolicyAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/roleManagement/directory/deletedItems/roleDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryDeletedItemRoleDefinition |
| GET | `/rolemanagement/directory/deleteditems/roledefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryDeletedItemRoleDefinition |
| GET | `/roleManagement/directory/resourceNamespaces` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryResourceNamespace |
| GET | `/roleManagement/directory/resourceNamespaces/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryResourceNamespace |
| GET | `/roleManagement/directory/resourceNamespaces/{id}/resourceActions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryResourceNamespaceResourceAction |
| GET | `/roleManagement/directory/resourceNamespaces/{id}/resourceActions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryResourceNamespaceResourceAction |
| GET | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on=parameterValue)` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/rolemanagement/directory/roledefinitions/{id}/assignedprincipals` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/roleManagement/directory/roleDefinitions/{id}/assignedPrincipals(transitive=@transitive,directoryScopeType='@directoryScopeType',directoryScopeId='@directoryScopeId')` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaAssignedRoleManagementDirectoryRoleDefinitionPrincipal |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilitySchedules` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleByCurrentUser |
| GET | `/roleManagement/directory/transitiveRoleAssignments?$filter=principalIdeq'{id}'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryTransitiveRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roleassignments` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roleassignments/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [directoryRoleTemplate](https://learn.microsoft.com/graph/api/resources/directoryroletemplate?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [scopedRoleMembership](https://learn.microsoft.com/graph/api/resources/scopedrolemembership?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [unifiedRbacResourceAction](https://learn.microsoft.com/graph/api/resources/unifiedrbacresourceaction?view=graph-rest-1.0)
- [unifiedRbacResourceNamespace](https://learn.microsoft.com/graph/api/resources/unifiedrbacresourcenamespace?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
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
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
