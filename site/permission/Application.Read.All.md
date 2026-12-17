# Application.Read.All

> Allows the app to read applications and service principals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Application.Read.All.html
Last changed: 2026-12-16 (2 APIs added)
Data checked: 2026-12-17

## Permission types

### Application

- Display name: Read all applications
- Description: Allows the app to read all applications and service principals without a signed-in user.
- ID: 9a5d68dd-52b0-4cc2-bd40-abcf44ac3a30
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read applications
- Description: Allows the app to read applications and service principals on behalf of the signed-in user.
- ID: c79f8feb-a9db-4090-85f9-90d820caa0eb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (170)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/applications` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplication, Get-MgBetaApplication |
| GET | `/applications(appId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplicationByAppId, Get-MgApplicationByUniqueName, Get-MgBetaApplicationByAppId, Get-MgBetaApplicationByUniqueName |
| GET | `/applications(appId='{id}')/extensionProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications(appId='{id}')/extensionProperties/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications(appId='{id}')/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Read.All (Delegated) |  |
| GET | `/applications(appId='{id}')/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications(appid={id})/allowedipranges` | beta | Application, Delegated |  |  |  |
| GET | `/applications(appid={id})/sponsors` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplication, Get-MgBetaApplication |
| GET | `/applications/{id}/allowedipranges` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/applications/{id}/appmanagementpolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/appmanagementpolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/applications/{id}/appManagementPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgApplicationAppManagementPolicyAppManagementPolicyByRef, Remove-MgBetaApplicationAppManagementPolicyAppManagementPolicyByRef |
| POST | `/applications/{id}/appManagementPolicies/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgApplicationAppManagementPolicyByRef, New-MgBetaApplicationAppManagementPolicyByRef |
| GET | `/applications/{id}/authorization` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/environmentAttributes` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/environmentAttributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/principalAttributes` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/principalAttributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/resources` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/resources/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/resources/{id}/actions` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/resources/{id}/actions/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/resources/{id}/attributes` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/resources/{id}/attributes/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/resourceSchema/resources/{id}/parents` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/roleDefinitions` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/roleDefinitions/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/authorization/roleDefinitions/{id}/inheritsPermissionsFrom` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/applications/{id}/extensionProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/extensionProperties/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplicationExtensionProperty, Get-MgBetaApplicationExtensionProperty |
| GET | `/applications/{id}/federatedIdentityCredentials` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplicationFederatedIdentityCredential, Get-MgBetaApplicationFederatedIdentityCredential |
| GET | `/applications/{id}/federatedIdentityCredentials/{id}` | beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), AgentIdentityBlueprint.Read.All (Delegated) | Get-MgBetaApplicationFederatedIdentityCredential |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Read.All (Application) |  |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Read.All (Application) |  |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions/{id}` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Read.All (Application) |  |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/owners` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprint.Read.All (Application) |  |
| GET | `/applications/{id}/microsoft.graph.agentIdentityBlueprint/sponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/onPremisesPublishing` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/onPremisesPublishing/segmentsConfiguration/microsoft.graph.ipSegmentConfiguration/applicationSegments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgApplicationOwner, Get-MgBetaApplicationOwner |
| GET | `/applications/{id}/pairwisebrokerembeddedappconfig` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}/perResourceAllowedScopes` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/pairwisebrokerembeddedappconfig/{id}/perResourceAllowedScopes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/{id}/sponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/applications/delta` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Directory.Read.All (Delegated) | Get-MgApplicationDelta, Get-MgBetaApplicationDelta |
| POST | `/applications/validatepartner` | beta | Delegated | Delegated |  |  |
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| GET | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItem, Get-MgBetaDirectoryDeletedItem |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsAdministrativeUnit, Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsApplication, Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsGroup, Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsServicePrincipal, Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsUser, Get-MgBetaDirectoryDeletedItemAsUser |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.administrativeUnit')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.application')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.appRoleAssignment')orisof('microsoft.graph.user')` | v1.0 | Delegated | Delegated |  | Get-MgDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.device')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.directoryRole')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.group')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.orgContact')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.servicePrincipal')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.user')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| POST | `/groups` | v1.0 | Application |  | Group.Create (Application) | New-MgGroup |
| PATCH | `/groups(uniqueName='uniqueName')` | v1.0, beta | Application |  |  | Update-MgGroupByUniqueName, Update-MgBetaGroupByUniqueName |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| POST | `/identity/conditionalAccess/policies` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | New-MgIdentityConditionalAccessPolicy, New-MgBetaIdentityConditionalAccessPolicy |
| PATCH | `/identity/conditionalAccess/policies/{id}` | v1.0, beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Update-MgIdentityConditionalAccessPolicy, Update-MgBetaIdentityConditionalAccessPolicy |
| PATCH | `/identity/continuousAccessEvaluationPolicy` | beta | Application, Delegated | Delegated | Policy.Read.All (Application) | Update-MgBetaIdentityContinuouAccessEvaluationPolicy |
| POST | `/me/checkmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/me/getmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| GET | `/policies/appManagementPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAppManagementPolicyApplyTo, Get-MgBetaPolicyAppManagementPolicyApplyTo |
| GET | `/policies/claimsMappingPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyClaimMappingPolicyApplyTo, Get-MgBetaPolicyClaimMappingPolicyApplyTo |
| GET | `/policies/homeRealmDiscoveryPolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyHomeRealmDiscoveryPolicyApplyTo, Get-MgBetaPolicyHomeRealmDiscoveryPolicyApplyTo |
| GET | `/policies/tokenIssuancePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenIssuancePolicyApplyTo, Get-MgBetaPolicyTokenIssuancePolicyApplyTo |
| GET | `/policies/tokenLifetimePolicies/{id}/appliesTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyTokenLifetimePolicyApplyTo, Get-MgBetaPolicyTokenLifetimePolicyApplyTo |
| GET | `/schemaExtensions` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgSchemaExtension, Get-MgBetaSchemaExtension |
| GET | `/schemaExtensions/{id}` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgSchemaExtension, Get-MgBetaSchemaExtension |
| GET | `/servicePrincipals` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| GET | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalByAppId, Get-MgBetaServicePrincipalByAppId |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignedTo` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/servicePrincipals(appId='{id}')/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/createdObjects` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/delegatedPermissionClassifications` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/memberOf` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.Read.All (Application) |  |
| GET | `/servicePrincipals(appId='{id}')/ownedObjects` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/owners` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/transitiveMemberOf` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/serviceprincipals(appid={id})/inheritedapproleassignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/serviceprincipals(appid={id})/sponsors` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipal, Get-MgBetaServicePrincipal |
| DELETE | `/servicePrincipals/{id}/appManagementPolicies/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalAppRoleAssignedTo, Get-MgBetaServicePrincipalAppRoleAssignedTo |
| POST | `/servicePrincipals/{id}/appRoleAssignedTo` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalAppRoleAssignedTo, New-MgBetaServicePrincipalAppRoleAssignedTo |
| GET | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/servicePrincipals/{id}/appRoleAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalAppRoleAssignment, New-MgBetaServicePrincipalAppRoleAssignment |
| GET | `/servicePrincipals/{id}/appRoleAssignments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgServicePrincipalAppRoleAssignment, Get-MgBetaServicePrincipalAppRoleAssignment |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| GET | `/servicePrincipals/{id}/createdObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalCreatedObject, Get-MgBetaServicePrincipalCreatedObject |
| GET | `/servicePrincipals/{id}/delegatedPermissionClassifications` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalDelegatedPermissionClassification, Get-MgBetaServicePrincipalDelegatedPermissionClassification |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| GET | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/serviceprincipals/{id}/inheritedapproleassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/memberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalMemberOf, Get-MgBetaServicePrincipalMemberOf |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated |  | AgentIdentity.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/memberOf` | v1.0, beta | Application, Delegated |  | AgentIdentity.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/ownedObjects` | v1.0, beta | Application, Delegated |  | AgentIdentity.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/owners` | v1.0, beta | Application, Delegated |  | AgentIdentity.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentity/transitiveMemberOf` | v1.0, beta | Application, Delegated |  | AgentIdentity.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/memberOf` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/ownedObjects` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/owners` | v1.0, beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.Read.All (Application) |  |
| GET | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/sponsors` | v1.0, beta | Application | Application |  |  |
| DELETE | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal/sponsors/{id}/$ref` | v1.0, beta | Application | Application |  |  |
| GET | `/servicePrincipals/{id}/ownedObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalOwnedObject, Get-MgBetaServicePrincipalOwnedObject |
| GET | `/servicePrincipals/{id}/owners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalOwner, Get-MgBetaServicePrincipalOwner |
| GET | `/servicePrincipals/{id}/permissionGrantPreApprovalPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalPermissionGrantPreApprovalPolicy |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRemoteDesktopSecurityConfiguration, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| GET | `/serviceprincipals/{id}/sponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalTransitiveMemberOf, Get-MgBetaServicePrincipalTransitiveMemberOf |
| GET | `/servicePrincipals/delta` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Directory.Read.All (Delegated) | Get-MgServicePrincipalDelta, Get-MgBetaServicePrincipalDelta |
| GET | `/servicePrincipals/microsoft.graph.agentIdentity/{id}/inheritedAppRoleAssignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/conditionalAccessPolicyCoverages` | beta | Delegated |  | Policy.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantConditionalAccessPolicyCoverage |
| GET | `/tenantRelationships/managedTenants/conditionalAccessPolicyCoverages/{id}` | beta | Delegated |  | Policy.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantConditionalAccessPolicyCoverage |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [approvedClientApp](https://learn.microsoft.com/graph/api/resources/approvedclientapp?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [claimsMappingPolicy](https://learn.microsoft.com/graph/api/resources/claimsmappingpolicy?view=graph-rest-1.0)
- [conditionalAccessApplications](https://learn.microsoft.com/graph/api/resources/conditionalaccessapplications?view=graph-rest-1.0)
- [conditionalAccessGrantControls](https://learn.microsoft.com/graph/api/resources/conditionalaccessgrantcontrols?view=graph-rest-1.0)
- [conditionalAccessPolicy](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicy?view=graph-rest-1.0)
- [conditionalAccessSessionControls](https://learn.microsoft.com/graph/api/resources/conditionalaccesssessioncontrols?view=graph-rest-1.0)
- [conditionalAccessUsers](https://learn.microsoft.com/graph/api/resources/conditionalaccessusers?view=graph-rest-1.0)
- [continuousAccessEvaluationPolicy](https://learn.microsoft.com/graph/api/resources/continuousaccessevaluationpolicy?view=graph-rest-1.0)
- [delegatedPermissionClassification](https://learn.microsoft.com/graph/api/resources/delegatedpermissionclassification?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [extensionproperty](https://learn.microsoft.com/graph/api/resources/extensionproperty?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [federatedIdentityCredential](https://learn.microsoft.com/graph/api/resources/federatedidentitycredential?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [homeRealmDiscoveryPolicy](https://learn.microsoft.com/graph/api/resources/homerealmdiscoverypolicy?view=graph-rest-1.0)
- [inheritablePermission](https://learn.microsoft.com/graph/api/resources/inheritablepermission?view=graph-rest-1.0)
- [ipApplicationSegment](https://learn.microsoft.com/graph/api/resources/ipapplicationsegment?view=graph-rest-1.0)
- [conditionalAccessPolicyCoverage](https://learn.microsoft.com/graph/api/resources/managedtenants-conditionalaccesspolicycoverage?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [permissionGrantPreApprovalPolicy](https://learn.microsoft.com/graph/api/resources/permissiongrantpreapprovalpolicy?view=graph-rest-1.0)
- [remoteDesktopSecurityConfiguration](https://learn.microsoft.com/graph/api/resources/remotedesktopsecurityconfiguration?view=graph-rest-1.0)
- [schemaextension](https://learn.microsoft.com/graph/api/resources/schemaextension?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [targetDeviceGroup](https://learn.microsoft.com/graph/api/resources/targetdevicegroup?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [tenantAppManagementPolicy](https://learn.microsoft.com/graph/api/resources/tenantappmanagementpolicy?view=graph-rest-1.0)
- [tokenIssuancePolicy](https://learn.microsoft.com/graph/api/resources/tokenissuancepolicy?view=graph-rest-1.0)
- [tokenLifetimePolicy](https://learn.microsoft.com/graph/api/resources/tokenlifetimepolicy?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
