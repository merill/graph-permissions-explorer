# RoleManagement.ReadWrite.Directory

> Allows the app to read and manage the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user. This includes instantiating directory roles and managing directory role membership, and reading directory role templates, directory roles and memberships.

Source: https://graphpermissions.merill.net/permission/RoleManagement.ReadWrite.Directory.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all directory RBAC settings
- Description: Allows the app to read and manage the role-based access control (RBAC) settings for your company's directory, without a signed-in user. This includes instantiating directory roles and managing directory role membership, and reading directory role templates, directory roles and memberships.
- ID: 9e3f62cf-ca93-4989-b6ce-bf83c28f9fe8
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write directory RBAC settings
- Description: Allows the app to read and manage the role-based access control (RBAC) settings for your company's directory, on behalf of the signed-in user. This includes instantiating directory roles and managing directory role membership, and reading directory role templates, directory roles and memberships.
- ID: d01b97e9-cbc0-49fe-810a-750afd5527a3
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## Notes

> [!CAUTION]
> Permissions that allow granting authorization, such as *RoleManagement.ReadWrite.Directory*, allow an application to grant additional privileges to itself, other applications, or any user. Use caution when granting any of these permissions.
>
> With the _RoleManagement.ReadWrite.Directory_ permission an application can read and write `/directoryRoles` and `/roleManagement/directory/*`. This includes adding and removing members to and from Microsoft Entra roles, and working with PIM for Microsoft Entra roles APIs.

## APIs (102)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/scopedRoleMembers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitScopedRoleMember |
| POST | `/administrativeUnits/{id}/scopedRoleMembers` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/administrativeUnits/{id}/scopedRoleMembers/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitScopedRoleMember |
| DELETE | `/administrativeUnits/{id}/scopedRoleMembers/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaAdministrativeUnitScopedRoleMember |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| POST | `/directory/administrativeUnits/{id}/scopedRoleMembers` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgDirectoryAdministrativeUnitScopedRoleMember |
| GET | `/directory/administrativeUnits/{id}/scopedRoleMembers/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitScopedRoleMember |
| DELETE | `/directory/administrativeUnits/{id}/scopedRoleMembers/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgDirectoryAdministrativeUnitScopedRoleMember |
| GET | `/directoryRoles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| POST | `/directoryRoles` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryRole, New-MgBetaDirectoryRole |
| GET | `/directoryRoles(roleTemplateId='{id}')` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) | Get-MgDirectoryRoleByRoleTemplateId, Get-MgBetaDirectoryRoleByRoleTemplateId |
| GET | `/directoryRoles(roleTemplateId='{id}')/members` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| DELETE | `/directoryRoles(roleTemplateId='{id}')/members/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoles(roleTemplateId='{id}')/scopedMembers` | v1.0, beta | Application, Delegated |  | Directory.Read.All (Application) |  |
| DELETE | `/directoryroles(roletemplateid={id})/members/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoles/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRole, Get-MgBetaDirectoryRole |
| POST | `/directoryroles/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoles/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRoleMember, Get-MgBetaDirectoryRoleMember |
| DELETE | `/directoryroles/{id}/members/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/directoryRoles/{id}/members/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDirectoryRoleMemberDirectoryObjectByRef, Remove-MgBetaDirectoryRoleMemberDirectoryObjectByRef |
| POST | `/directoryRoles/{id}/members/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryRoleMemberByRef, New-MgBetaDirectoryRoleMemberByRef |
| GET | `/directoryroles/{id}/scopedMembers` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleScopedMember, Get-MgBetaDirectoryRoleScopedMember |
| GET | `/directoryRoles/delta` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleDelta, Get-MgBetaDirectoryRoleDelta |
| POST | `/directoryroles/roletemplateid={id}/members` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/directoryRoles/roleTemplateId={id}/members/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directoryRoleTemplates` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| GET | `/directoryRoleTemplates/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgDirectoryRoleTemplate, Get-MgBetaDirectoryRoleTemplate |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroup, Update-MgBetaGroup |
| DELETE | `/groups/{id}/members/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupMemberDirectoryObjectByRef, Remove-MgBetaGroupMemberDirectoryObjectByRef |
| POST | `/groups/{id}/members/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgGroupMemberByRef, New-MgBetaGroupMemberByRef |
| GET | `/policies/roleManagementPolicies?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicy, Get-MgBetaPolicyRoleManagementPolicy |
| PATCH | `/policies/roleManagementPolicies/{id}` | v1.0, beta | Application, Delegated |  | RoleManagementPolicy.ReadWrite.Directory (Delegated) | Update-MgPolicyRoleManagementPolicy, Update-MgBetaPolicyRoleManagementPolicy |
| GET | `/policies/roleManagementPolicies/{id}/effectiveRules` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgBetaPolicyRoleManagementPolicyEffectiveRule |
| GET | `/policies/roleManagementPolicies/{id}/rules` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyRule, Get-MgBetaPolicyRoleManagementPolicyRule |
| PATCH | `/policies/roleManagementPolicies/{id}/rules/{id}` | v1.0, beta | Application, Delegated |  | RoleManagementPolicy.ReadWrite.Directory (Delegated) | Update-MgPolicyRoleManagementPolicyRule, Update-MgBetaPolicyRoleManagementPolicyRule |
| GET | `/policies/roleManagementPolicyAssignments?$filter=scopeIdeq'/'andscopeTypeeq'DirectoryRole'` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| GET | `/policies/roleManagementPolicyAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.All (Application), RoleManagementPolicy.Read.Directory (Delegated) | Get-MgPolicyRoleManagementPolicyAssignment, Get-MgBetaPolicyRoleManagementPolicyAssignment |
| POST | `/rolemanagement/cloudpc/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | New-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| PATCH | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Update-MgBetaRoleManagementCloudPcRoleDefinition |
| DELETE | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| POST | `/roleManagement/deviceManagement/roleDefinitions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| PATCH | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementDeviceManagementRoleDefinition |
| DELETE | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/roleManagement/directory/deletedItems/roleDefinitions` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryDeletedItemRoleDefinition |
| GET | `/rolemanagement/directory/deleteditems/roledefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDirectoryDeletedItemRoleDefinition |
| DELETE | `/rolemanagement/directory/deleteditems/roledefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementDirectoryDeletedItemRoleDefinition |
| POST | `/roleManagement/directory/deletedItems/roleDefinitions/{id}/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  | Restore-MgBetaRoleManagementDirectoryDeletedItemRoleDefinition |
| GET | `/roleManagement/directory/resourceNamespaces` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespace |
| GET | `/roleManagement/directory/resourceNamespaces/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespace |
| GET | `/roleManagement/directory/resourceNamespaces/{id}/resourceActions` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespaceResourceAction |
| GET | `/roleManagement/directory/resourceNamespaces/{id}/resourceActions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryResourceNamespaceResourceAction |
| GET | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| POST | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgRoleManagementDirectoryRoleAssignment, New-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| DELETE | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgRoleManagementDirectoryRoleAssignment, Remove-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleInstance |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleInstances/filterByCurrentUser(on=parameterValue)` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests` | v1.0, beta | Application, Delegated | Application | RoleAssignmentSchedule.ReadWrite.Directory (Delegated) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| POST | `/roleManagement/directory/roleAssignmentScheduleRequests` | v1.0, beta | Application, Delegated | Application | RoleAssignmentSchedule.ReadWrite.Directory (Delegated) | New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, New-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.ReadWrite.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| POST | `/roleManagement/directory/roleAssignmentScheduleRequests/{id}/cancel` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.ReadWrite.Directory (Application) | Stop-MgRoleManagementDirectoryRoleAssignmentScheduleRequest, Stop-MgBetaRoleManagementDirectoryRoleAssignmentScheduleRequest |
| POST | `/roleManagement/directory/roleAssignmentScheduleRequests/{id}/updateRequest` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.ReadWrite.Directory (Application) | Invoke-MgUpdateRoleManagementDirectoryRoleAssignmentScheduleRequest |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.ReadWrite.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentScheduleRequests/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.ReadWrite.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignmentSchedule, Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/roleManagement/directory/roleAssignmentSchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleAssignmentSchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleAssignmentScheduleByCurrentUser |
| GET | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleDefinition |
| POST | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementDirectoryRoleDefinition |
| PATCH | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgRoleManagementDirectoryRoleDefinition |
| DELETE | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgRoleManagementDirectoryRoleDefinition |
| GET | `/rolemanagement/directory/roledefinitions/{id}/assignedprincipals` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) |  |
| GET | `/roleManagement/directory/roleDefinitions/{id}/assignedPrincipals(transitive=@transitive,directoryScopeType='@directoryScopeType',directoryScopeId='@directoryScopeId')` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Invoke-MgBetaAssignedRoleManagementDirectoryRoleDefinitionPrincipal |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleInstance |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilityScheduleInstances/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleEligibilityScheduleInstanceByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilityScheduleRequests` | v1.0, beta | Application, Delegated | Application | RoleEligibilitySchedule.ReadWrite.Directory (Delegated) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| POST | `/roleManagement/directory/roleEligibilityScheduleRequests` | v1.0, beta | Application, Delegated | Application | RoleEligibilitySchedule.ReadWrite.Directory (Delegated) | New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, New-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| GET | `/roleManagement/directory/roleEligibilityScheduleRequests/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.ReadWrite.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, Get-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| POST | `/roleManagement/directory/roleEligibilityScheduleRequests/{id}/cancel` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.ReadWrite.Directory (Application) | Stop-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, Stop-MgBetaRoleManagementDirectoryRoleEligibilityScheduleRequest |
| GET | `/roleManagement/directory/roleEligibilityScheduleRequests/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.ReadWrite.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/RoleEligibilityScheduleRequests/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.ReadWrite.Directory (Application) | Invoke-MgBetaFilterRoleManagementDirectoryRoleEligibilityScheduleRequestByCurrentUser |
| GET | `/roleManagement/directory/roleEligibilitySchedules` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/{id}` | v1.0, beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleEligibilitySchedule, Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule |
| GET | `/roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='parameterValue')` | v1.0 | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) | Invoke-MgFilterRoleManagementDirectoryRoleEligibilityScheduleByCurrentUser |
| GET | `/roleManagement/directory/transitiveRoleAssignments?$filter=principalIdeq'{id}'` | beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgBetaRoleManagementDirectoryTransitiveRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roleassignments` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| POST | `/rolemanagement/entitlementmanagement/roleassignments` | v1.0, beta | Application, Delegated |  | EntitlementManagement.ReadWrite.All (Application) | New-MgRoleManagementEntitlementManagementRoleAssignment, New-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roleassignments/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| DELETE | `/rolemanagement/entitlementmanagement/roleassignments/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.ReadWrite.All (Application) | Remove-MgRoleManagementEntitlementManagementRoleAssignment, Remove-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `roleManagement/directory/roleEligibilitySchedules/filterByCurrentUser(on='principal')` | beta | Application, Delegated |  | RoleEligibilitySchedule.Read.Directory (Application) |  |

## Data it exposes

- [approvalSettings](https://learn.microsoft.com/graph/api/resources/approvalsettings?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [directoryRoleTemplate](https://learn.microsoft.com/graph/api/resources/directoryroletemplate?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [roleManagementCustomCalloutExtension](https://learn.microsoft.com/graph/api/resources/rolemanagementcustomcalloutextension?view=graph-rest-1.0)
- [scopedRoleMembership](https://learn.microsoft.com/graph/api/resources/scopedrolemembership?view=graph-rest-1.0)
- [ticketInfo](https://learn.microsoft.com/graph/api/resources/ticketinfo?view=graph-rest-1.0)
- [unifiedRbacResourceAction](https://learn.microsoft.com/graph/api/resources/unifiedrbacresourceaction?view=graph-rest-1.0)
- [unifiedRbacResourceNamespace](https://learn.microsoft.com/graph/api/resources/unifiedrbacresourcenamespace?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentSchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedule?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentscheduleinstance?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRoleEligibilitySchedule](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityschedule?view=graph-rest-1.0)
- [unifiedRoleEligibilityScheduleInstance](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityscheduleinstance?view=graph-rest-1.0)
- [unifiedRoleEligibilityScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleeligibilityschedulerequest?view=graph-rest-1.0)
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
- [unifiedRolePermission](https://learn.microsoft.com/graph/api/resources/unifiedrolepermission?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
