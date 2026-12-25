# EntitlementManagement.Read.All

> Allows the app to read access packages and related entitlement management resources on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EntitlementManagement.Read.All.html
Last changed: 2026-12-24 (2 APIs added)
Data checked: 2026-12-25

## Permission types

### Application

- Display name: Read all entitlement management resources
- Description: Allows the app to read access packages and related entitlement management resources without a signed-in user.
- ID: c74fd47d-ed3c-45c3-9a9e-b8676de685d2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all entitlement management resources
- Description: Allows the app to read access packages and related entitlement management resources on behalf of the signed-in user.
- ID: 5449aa12-1393-4ea2-a7c7-d0e06c1a56b2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (106)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identitygovernance/accessevaluationdetections` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessevaluationdetections/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessevaluationpolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessevaluationpolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessguardian/customextensions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessguardian/customextensions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessguardian/customextensions/microsoft.graph.accessremediationextension` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/detections/{id}/catalog` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets/{id}/catalog` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/remediations/{id}/catalog` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps` | beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentPolicy |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentPolicy |
| GET | `/identitygovernance/entitlementmanagement/accesspackageassignmentpolicypresets` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/accesspackageassignmentpolicypresets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/filterByCurrentUser(on='parameterValue')` | beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentRequestByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentResourceRoles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentResourceRole |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentResourceRoles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentResourceRole |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignment |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignments/additionalAccess(accessPackageId='parameterValue',incompatibleAccessPackageId='parameterValue')` | beta | Delegated | Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignments/filterByCurrentUser(on='parameterValue')` | beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalog |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalog |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageCustomWorkflowExtensions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageCustomWorkflowExtension |
| POST | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageCustomWorkflowExtensions` | beta | Application | Application |  | New-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageCustomWorkflowExtensions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageResourceRoles?$filter=(originSystem+eq+%27{id}%27+and+accessPackageResource/id+eq+%27{id}%27)&$expand=accessPackageResource` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageResourceRole |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageResources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageResource |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/customAccessPackageWorkflowExtensions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalogCustomAccessPackageWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/customAccessPackageWorkflowExtensions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalogCustomAccessPackageWorkflowExtension |
| GET | `/identitygovernance/entitlementmanagement/accesspackageresourceenvironments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageResourceEnvironment |
| GET | `/identityGovernance/entitlementManagement/accessPackageResourceEnvironments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageResourceEnvironment |
| GET | `/identityGovernance/entitlementManagement/accessPackageResourceRequests` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageResourceRequest |
| GET | `/identityGovernance/entitlementManagement/accessPackages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackage, Get-MgBetaEntitlementManagementAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackage, Get-MgBetaEntitlementManagementAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}?$expand=accessPackageResourceRoleScopes($expand=accessPackageResourceRole,accessPackageResourceScope)` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}?$expand=resourceRoleScopes($expand=role,scope)` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}/accessPackagesIncompatibleWith` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackageIncompatibleWith, Get-MgBetaEntitlementManagementAccessPackageIncompatibleWith |
| GET | `/identitygovernance/entitlementmanagement/accesspackages/{id}/getaccesspackageassignmentpolicypresets` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/getApplicablePolicyRequirements` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Get-MgEntitlementManagementAccessPackageApplicablePolicyRequirement, Get-MgBetaEntitlementManagementAccessPackageApplicablePolicyRequirement |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleAccessPackages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackageIncompatibleAccessPackage, Get-MgBetaEntitlementManagementAccessPackageIncompatibleAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackageIncompatibleGroup, Get-MgBetaEntitlementManagementAccessPackageIncompatibleGroup |
| GET | `/identityGovernance/entitlementManagement/accessPackages/filterByCurrentUser(on='allowedRequestor')` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAccessPackageByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAccessPackageByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageSuggestions/filterByCurrentUser(on='{id}')` | v1.0 | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAccessPackageSuggestionByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageSuggestions/filterByCurrentUser(on={id})` | beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgBetaFilterEntitlementManagementAccessPackageSuggestionByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/assignmentPolicies` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignmentPolicy |
| GET | `/identityGovernance/entitlementManagement/assignmentPolicies/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignmentPolicy |
| GET | `/identityGovernance/entitlementManagement/assignmentRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignmentRequest, Get-MgBetaEntitlementManagementAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/assignmentRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignmentRequest, Get-MgBetaEntitlementManagementAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/assignmentRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAssignmentRequestByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAssignmentRequestByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/assignments` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignment |
| GET | `/identityGovernance/entitlementManagement/assignments/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignment |
| GET | `/identityGovernance/entitlementManagement/assignments/additionalAccess(accessPackageId='parameterValue',incompatibleAccessPackageId='parameterValue')` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/assignments/filterByCurrentUser(on='parameterValue')` | v1.0 | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAssignmentByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/availableAccessPackages/{id}/resourceRoleScopes` | v1.0, beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Get-MgEntitlementManagementAvailableAccessPackageResourceRoleScope, Get-MgBetaEntitlementManagementAvailableAccessPackageResourceRoleScope |
| GET | `/identityGovernance/entitlementManagement/catalogs` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalog |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalog |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/customWorkflowExtensions` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalogCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/customWorkflowExtensions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalogCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resourceRoles?$filter=(originSystem+eq+%27{id}%27+and+resource/id+eq+%27{id}%27)&$expand=resource` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalogResourceRole |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resources` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalogResource |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalogResourceUploadSession |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalogResourceUploadSession |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganization, Get-MgBetaEntitlementManagementConnectedOrganization |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganization, Get-MgBetaEntitlementManagementConnectedOrganization |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/externalSponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganizationExternalSponsor, Get-MgBetaEntitlementManagementConnectedOrganizationExternalSponsor |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/internalSponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganizationInternalSponsor, Get-MgBetaEntitlementManagementConnectedOrganizationInternalSponsor |
| GET | `/identitygovernance/entitlementmanagement/controlconfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementControlConfiguration, Get-MgBetaEntitlementManagementControlConfiguration |
| GET | `/identityGovernance/entitlementManagement/controlConfigurations/endUserSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/controlConfigurations/entraIdProtectionRiskyUserApproval` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/controlConfigurations/insiderRiskyUserApproval` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/{id}` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/{id}/request` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/filterbycurrentidentity(on={id})` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/{id}` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/filterbycurrentidentity(on={id})` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/externalOriginResourceConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementExternalOriginResourceConnector, Get-MgBetaEntitlementManagementExternalOriginResourceConnector |
| GET | `/identityGovernance/entitlementManagement/externalOriginResourceConnectors/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementExternalOriginResourceConnector |
| GET | `/identityGovernance/entitlementManagement/resourceRequests` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementResourceRequest |
| GET | `/identityGovernance/entitlementManagement/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementSetting, Get-MgBetaEntitlementManagementSetting |
| POST | `/identityGovernance/insights/accessDriftReport/microsoft.graph.downloadFile` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityGovernance/insights/accessDriftReport/microsoft.graph.generateDownloadUri` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/insights/accessDriftSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/insights/accessDriftSummary/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/insights/accessDriftSummary/{id}/details` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/identityGovernance/approverDelegate` | beta | Delegated | Delegated |  |  |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Delegated |  | DeviceManagementRBAC.Read.All (Delegated) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/rolemanagement/entitlementmanagement/roleassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roleassignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roledefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementEntitlementManagementRoleDefinition, Get-MgBetaRoleManagementEntitlementManagementRoleDefinition |
| GET | `/rolemanagement/entitlementmanagement/roledefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementEntitlementManagementRoleDefinition, Get-MgBetaRoleManagementEntitlementManagementRoleDefinition |
| GET | `identityGovernance/entitlementManagement/accessPackageResourceEnvironments?$filter=originSystemeq'SharePointOnline'` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `identityGovernance/entitlementManagement/resourceEnvironments?$filter=originSystemeq'SharePointOnline'` | v1.0 | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [accessDriftDetail](https://learn.microsoft.com/graph/api/resources/accessdriftdetail?view=graph-rest-1.0)
- [accessDriftReport](https://learn.microsoft.com/graph/api/resources/accessdriftreport?view=graph-rest-1.0)
- [accessDriftReportRequest](https://learn.microsoft.com/graph/api/resources/accessdriftreportrequest?view=graph-rest-1.0)
- [accessDriftSummary](https://learn.microsoft.com/graph/api/resources/accessdriftsummary?view=graph-rest-1.0)
- [accessPackage](https://learn.microsoft.com/graph/api/resources/accesspackage?view=graph-rest-1.0)
- [accessPackageAssignment](https://learn.microsoft.com/graph/api/resources/accesspackageassignment?view=graph-rest-1.0)
- [accesspackageassignment-accesspackageassignmentfilterbycurrentuseroptions](https://learn.microsoft.com/graph/api/resources/accesspackageassignment-accesspackageassignmentfilterbycurrentuseroptions?view=graph-rest-1.0)
- [accessPackageAssignmentPolicy](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentpolicy?view=graph-rest-1.0)
- [accessPackageAssignmentRequest](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0)
- [accesspackageassignmentrequestfilterbycurrentuseroptions](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestfilterbycurrentuseroptions?view=graph-rest-1.0)
- [accessPackageAssignmentRequestRequirements](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestrequirements?view=graph-rest-1.0)
- [accessPackageAssignmentRequestWorkflowExtension](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestworkflowextension?view=graph-rest-1.0)
- [accessPackageAssignmentResourceRole](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentresourcerole?view=graph-rest-1.0)
- [accessPackageAssignmentWorkflowExtension](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentworkflowextension?view=graph-rest-1.0)
- [accessPackageCatalog](https://learn.microsoft.com/graph/api/resources/accesspackagecatalog?view=graph-rest-1.0)
- [accessPackageResource](https://learn.microsoft.com/graph/api/resources/accesspackageresource?view=graph-rest-1.0)
- [accessPackageResourceEnvironment](https://learn.microsoft.com/graph/api/resources/accesspackageresourceenvironment?view=graph-rest-1.0)
- [accessPackageResourceRequest](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerequest?view=graph-rest-1.0)
- [accessPackageResourceRole](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerole?view=graph-rest-1.0)
- [accessPackageResourceRoleScope](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerolescope?view=graph-rest-1.0)
- [accessPackageResourceScope](https://learn.microsoft.com/graph/api/resources/accesspackageresourcescope?view=graph-rest-1.0)
- [accessPackageSuggestion](https://learn.microsoft.com/graph/api/resources/accesspackagesuggestion?view=graph-rest-1.0)
- [approval](https://learn.microsoft.com/graph/api/resources/approval?view=graph-rest-1.0)
- [approvalStage](https://learn.microsoft.com/graph/api/resources/approvalstage?view=graph-rest-1.0)
- [approvalStep](https://learn.microsoft.com/graph/api/resources/approvalstep?view=graph-rest-1.0)
- [approverDelegate](https://learn.microsoft.com/graph/api/resources/approverdelegate?view=graph-rest-1.0)
- [availableAccessPackage](https://learn.microsoft.com/graph/api/resources/availableaccesspackage?view=graph-rest-1.0)
- [connectedOrganization](https://learn.microsoft.com/graph/api/resources/connectedorganization?view=graph-rest-1.0)
- [customaccesspackageworkflowextension](https://learn.microsoft.com/graph/api/resources/customaccesspackageworkflowextension?view=graph-rest-1.0)
- [customDataProvidedResourceFile](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourcefile?view=graph-rest-1.0)
- [customDataProvidedResourceUploadSession](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourceuploadsession?view=graph-rest-1.0)
- [customExtensionAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionauthenticationconfiguration?view=graph-rest-1.0)
- [customExtensionCallbackConfiguration](https://learn.microsoft.com/graph/api/resources/customextensioncallbackconfiguration?view=graph-rest-1.0)
- [customExtensionEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionendpointconfiguration?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [endUserSettings](https://learn.microsoft.com/graph/api/resources/endusersettings?view=graph-rest-1.0)
- [entitlementmanagement-overview](https://learn.microsoft.com/graph/api/resources/entitlementmanagement-overview?view=graph-rest-1.0)
- [entitlementManagementSettings](https://learn.microsoft.com/graph/api/resources/entitlementmanagementsettings?view=graph-rest-1.0)
- [entraIdProtectionRiskyUserApproval](https://learn.microsoft.com/graph/api/resources/entraidprotectionriskyuserapproval?view=graph-rest-1.0)
- [externalOriginResourceConnector](https://learn.microsoft.com/graph/api/resources/externaloriginresourceconnector?view=graph-rest-1.0)
- [externalSponsors](https://learn.microsoft.com/graph/api/resources/externalsponsors?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [insiderRiskyUserApproval](https://learn.microsoft.com/graph/api/resources/insiderriskyuserapproval?view=graph-rest-1.0)
- [internalSponsors](https://learn.microsoft.com/graph/api/resources/internalsponsors?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedulerequest?view=graph-rest-1.0)
- [privilegedidentitymanagement-for-groups-api-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagement-for-groups-api-overview?view=graph-rest-1.0)
- [privilegedidentitymanagementv3-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagementv3-overview?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
