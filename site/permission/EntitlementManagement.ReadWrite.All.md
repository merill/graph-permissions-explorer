# EntitlementManagement.ReadWrite.All

> Allows the app to request access to and management of access packages and related entitlement management resources on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EntitlementManagement.ReadWrite.All.html
Last changed: 2026-12-24 (9 APIs added)
Data checked: 2026-12-24

## Permission types

### Application

- Display name: Read and write all entitlement management resources
- Description: Allows the app to read and write access packages and related entitlement management resources without a signed-in user.
- ID: 9acd699f-1e81-4958-b001-93b1d2506e19
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write entitlement management resources
- Description: Allows the app to request access to and management of access packages and related entitlement management resources on behalf of the signed-in user.
- ID: ae7a573d-81d7-432b-ad44-4ed5c9d89038
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## Notes

> [!CAUTION]
> Permissions that allow granting authorization, such as *EntitlementManagement.ReadWrite.All*, allow an application to grant additional privileges to itself, other applications, or any user. Use caution when granting any of these permissions.
>
> With the _EntitlementManagement.ReadWrite.All_ permission, an application can manage authorizations for all resources that have been [onboarded by resource owners to entitlement management catalogs](https://docs.microsoft.com/entra/id-governance/entitlement-management-catalog-create). This includes Microsoft Entra role assignments, app role assignments and API permissions (including Microsoft Graph) of Microsoft Entra integrated apps, Azure resource roles, SharePoint site roles, group memberships, and more. For details, see [Add a resource to a catalog](https://docs.microsoft.com/graph/api/entitlementmanagement-post-resourcerequests).

## APIs (223)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
|  | `"isApprovalRequired":true,` | beta | Application, Delegated | Application, Delegated |  |  |
|  | `"minimumRiskLevel":"elevated"` | beta | Application, Delegated | Application, Delegated |  |  |
| { | `{` | beta | Application, Delegated | Application, Delegated |  |  |
| } | `}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessevaluationdetections` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identitygovernance/accessevaluationdetections/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| PATCH | `/identitygovernance/accessevaluationdetections/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identitygovernance/accessevaluationdetections/{id}/remediate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identitygovernance/accessevaluationdetections/remediate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessevaluationpolicies` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identitygovernance/accessevaluationpolicies/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identitygovernance/accessguardian/customextensions` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| POST | `/identitygovernance/accessguardian/customextensions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessguardian/customextensions/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| PATCH | `/identitygovernance/accessguardian/customextensions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identitygovernance/accessguardian/customextensions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessguardian/customextensions/microsoft.graph.accessremediationextension` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| POST | `/identitygovernance/catalogs/{id}/accessevaluationpolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identitygovernance/catalogs/{id}/accessevaluationpolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identitygovernance/catalogs/{id}/accessevaluationpolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/catalogs/{id}/accessPackageResources/{id}/uploadSessions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceCatalogAccessPackageResourceUploadSession |
| POST | `/identityGovernance/catalogs/{id}/accessPackageResources/{id}/uploadSessions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentityGovernanceCatalogAccessPackageResourceUploadSession |
| GET | `/identityGovernance/catalogs/{id}/accessPackageResources/{id}/uploadSessions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceCatalogAccessPackageResourceUploadSession |
| PATCH | `/identityGovernance/catalogs/{id}/accessPackageResources/{id}/uploadSessions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityGovernanceCatalogAccessPackageResourceUploadSession |
| DELETE | `/identityGovernance/catalogs/{id}/accessPackageResources/{id}/uploadSessions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityGovernanceCatalogAccessPackageResourceUploadSession |
| POST | `/identityGovernance/catalogs/{id}/accessPackageResources/{id}/uploadSessions/{id}/uploadFile` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUploadIdentityGovernanceCatalogAccessPackageResourceUploadSessionFile |
| GET | `/identitygovernance/dynamicpermissionsmanagement/detections/{id}/catalog` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| POST | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| PATCH | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/incompatiblepermissionsets/{id}/catalog` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/remediations/{id}/catalog` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages/{id}` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| PATCH | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/stages/{id}` | v1.0 | Delegated | Delegated |  | Update-MgEntitlementManagementAccessPackageAssignmentApprovalStage |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| PATCH | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/{id}/steps/{id}` | beta | Delegated | Delegated |  | Update-MgBetaEntitlementManagementAccessPackageAssignmentApprovalStep |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentApprovals/filterByCurrentUser(on='approver')` | v1.0, beta | Delegated | Delegated |  | Invoke-MgFilterEntitlementManagementAccessPackageAssignmentApprovalByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentApprovalByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentPolicy |
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignmentPolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaEntitlementManagementAccessPackageAssignmentPolicy |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentPolicy |
| PUT | `/identityGovernance/entitlementManagement/accessPackageAssignmentPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaEntitlementManagementAccessPackageAssignmentPolicy |
| DELETE | `/identityGovernance/entitlementManagement/accessPackageAssignmentPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaEntitlementManagementAccessPackageAssignmentPolicy |
| GET | `/identitygovernance/entitlementmanagement/accesspackageassignmentpolicypresets` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identitygovernance/entitlementmanagement/accesspackageassignmentpolicypresets` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/accesspackageassignmentpolicypresets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/identitygovernance/entitlementmanagement/accesspackageassignmentpolicypresets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identitygovernance/entitlementmanagement/accesspackageassignmentpolicypresets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests` | beta | Application, Delegated | Application | EntitlementManagement.Read.All (Delegated) | Get-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests` | beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | New-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| DELETE | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/{id}/cancel` | beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Stop-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/{id}/reprocess` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/{id}/resume` | beta | Application, Delegated | Application, Delegated |  | Resume-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/filterByCurrentUser(on='parameterValue')` | beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentRequestByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentResourceRoles` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageAssignmentResourceRole |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentResourceRoles/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageAssignmentResourceRole |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignments` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageAssignment |
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignments/{id}/reprocess` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaEntitlementManagementAccessPackageAssignment |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignments/additionalAccess(accessPackageId='parameterValue',incompatibleAccessPackageId='parameterValue')` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignments/filterByCurrentUser(on='parameterValue')` | beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalog |
| POST | `/identityGovernance/entitlementManagement/accessPackageCatalogs` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaEntitlementManagementAccessPackageCatalog |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalog |
| PATCH | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaEntitlementManagementAccessPackageCatalog |
| DELETE | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaEntitlementManagementAccessPackageCatalog |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageCustomWorkflowExtensions` | beta | Application, Delegated | Delegated | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageCustomWorkflowExtension |
| POST | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageCustomWorkflowExtensions` | beta | Application, Delegated | Delegated | EntitlementManagement.Read.All (Application) | New-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageCustomWorkflowExtensions/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageResourceRoles?$filter=(originSystem+eq+%27{id}%27+and+accessPackageResource/id+eq+%27{id}%27)&$expand=accessPackageResource` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageResourceRole |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageResources` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageCatalogAccessPackageResource |
| POST | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/accessPackageResources/{id}/refresh` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/customAccessPackageWorkflowExtensions` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageCatalogCustomAccessPackageWorkflowExtension |
| POST | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/customAccessPackageWorkflowExtensions` | beta | Delegated | Delegated |  | New-MgBetaEntitlementManagementAccessPackageCatalogCustomAccessPackageWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/customAccessPackageWorkflowExtensions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageCatalogCustomAccessPackageWorkflowExtension |
| PUT | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/customAccessPackageWorkflowExtensions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityGovernance/entitlementManagement/accessPackageCatalogs/{id}/customAccessPackageWorkflowExtensions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaEntitlementManagementAccessPackageCatalogCustomAccessPackageWorkflowExtension |
| GET | `/identitygovernance/entitlementmanagement/accesspackageresourceenvironments` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageResourceEnvironment |
| GET | `/identityGovernance/entitlementManagement/accessPackageResourceEnvironments/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackageResourceEnvironment |
| GET | `/identityGovernance/entitlementManagement/accessPackageResourceRequests` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaEntitlementManagementAccessPackageResourceRequest |
| POST | `/identityGovernance/entitlementManagement/accessPackageResourceRequests` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaEntitlementManagementAccessPackageResourceRequest |
| GET | `/identityGovernance/entitlementManagement/accessPackages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackage, Get-MgBetaEntitlementManagementAccessPackage |
| POST | `/identityGovernance/entitlementManagement/accessPackages` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementAccessPackage, New-MgBetaEntitlementManagementAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementAccessPackage, Get-MgBetaEntitlementManagementAccessPackage |
| PATCH | `/identityGovernance/entitlementManagement/accessPackages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementAccessPackage, Update-MgBetaEntitlementManagementAccessPackage |
| DELETE | `/identityGovernance/entitlementManagement/accessPackages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementAccessPackage, Remove-MgBetaEntitlementManagementAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}?$expand=accessPackageResourceRoleScopes($expand=accessPackageResourceRole,accessPackageResourceScope)` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgBetaEntitlementManagementAccessPackage |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}?$expand=resourceRoleScopes($expand=role,scope)` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackage |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/accessPackageResourceRoleScopes` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaEntitlementManagementAccessPackageResourceRoleScope |
| DELETE | `/identityGovernance/entitlementManagement/accessPackages/{id}/accessPackageResourceRoleScopes/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaEntitlementManagementAccessPackageResourceRoleScope |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}/accessPackagesIncompatibleWith` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementAccessPackageIncompatibleWith, Get-MgBetaEntitlementManagementAccessPackageIncompatibleWith |
| POST | `/identitygovernance/entitlementmanagement/accesspackages/{id}/assignmentpolicypresets` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identitygovernance/entitlementmanagement/accesspackages/{id}/assignmentpolicypresets/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/accesspackages/{id}/getaccesspackageassignmentpolicypresets` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/getApplicablePolicyRequirements` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Get-MgEntitlementManagementAccessPackageApplicablePolicyRequirement, Get-MgBetaEntitlementManagementAccessPackageApplicablePolicyRequirement |
| POST | `/identitygovernance/entitlementmanagement/accesspackages/{id}/incompatibleaccesspackages` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleAccessPackages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackageIncompatibleAccessPackage, Get-MgBetaEntitlementManagementAccessPackageIncompatibleAccessPackage |
| DELETE | `/identitygovernance/entitlementmanagement/accesspackages/{id}/incompatibleaccesspackages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleAccessPackages/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleAccessPackages/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementAccessPackageIncompatibleAccessPackageByRef, New-MgBetaEntitlementManagementAccessPackageIncompatibleAccessPackageByRef |
| POST | `/identitygovernance/entitlementmanagement/accesspackages/{id}/incompatiblegroups` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAccessPackageIncompatibleGroup, Get-MgBetaEntitlementManagementAccessPackageIncompatibleGroup |
| DELETE | `/identitygovernance/entitlementmanagement/accesspackages/{id}/incompatiblegroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleGroups/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/incompatibleGroups/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementAccessPackageIncompatibleGroupByRef, New-MgBetaEntitlementManagementAccessPackageIncompatibleGroupByRef |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/moveToCatalog` | beta | Application, Delegated | Application, Delegated |  | Move-MgBetaEntitlementManagementAccessPackageToCatalog |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/resourceRoleScopes` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementAccessPackageResourceRoleScope |
| DELETE | `/identityGovernance/entitlementManagement/accessPackages/{id}/resourceRoleScopes/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementAccessPackageResourceRoleScope |
| GET | `/identityGovernance/entitlementManagement/accessPackages/filterByCurrentUser(on='allowedRequestor')` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAccessPackageByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAccessPackageByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageSuggestions/filterByCurrentUser(on='{id}')` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application), EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAccessPackageSuggestionByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageSuggestions/filterByCurrentUser(on={id})` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application), EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgBetaFilterEntitlementManagementAccessPackageSuggestionByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/assignmentPolicies` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignmentPolicy |
| POST | `/identityGovernance/entitlementManagement/assignmentPolicies` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementAssignmentPolicy |
| GET | `/identityGovernance/entitlementManagement/assignmentPolicies/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignmentPolicy |
| PUT | `/identityGovernance/entitlementManagement/assignmentPolicies/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Set-MgEntitlementManagementAssignmentPolicy |
| DELETE | `/identityGovernance/entitlementManagement/assignmentPolicies/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementAssignmentPolicy |
| GET | `/identityGovernance/entitlementManagement/assignmentRequests` | v1.0, beta | Application, Delegated | Application | EntitlementManagement.Read.All (Delegated) | Get-MgEntitlementManagementAssignmentRequest, Get-MgBetaEntitlementManagementAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/assignmentRequests` | v1.0, beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | New-MgEntitlementManagementAssignmentRequest, New-MgBetaEntitlementManagementAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/assignmentRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementAssignmentRequest, Get-MgBetaEntitlementManagementAssignmentRequest |
| DELETE | `/identityGovernance/entitlementManagement/assignmentRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementAssignmentRequest, Remove-MgBetaEntitlementManagementAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/assignmentRequests/{id}/cancel` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Stop-MgEntitlementManagementAssignmentRequest, Stop-MgBetaEntitlementManagementAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/assignmentRequests/{id}/reprocess` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementAssignmentRequest, Update-MgBetaEntitlementManagementAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/assignmentRequests/{id}/resume` | v1.0, beta | Application, Delegated | Application, Delegated |  | Resume-MgEntitlementManagementAssignmentRequest, Resume-MgBetaEntitlementManagementAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/assignmentRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAssignmentRequestByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAssignmentRequestByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/assignments` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementAssignment |
| GET | `/identityGovernance/entitlementManagement/assignments/{id}` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementAssignment |
| POST | `/identityGovernance/entitlementManagement/assignments/{id}/reprocess` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementAssignment |
| GET | `/identityGovernance/entitlementManagement/assignments/additionalAccess(accessPackageId='parameterValue',incompatibleAccessPackageId='parameterValue')` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identityGovernance/entitlementManagement/assignments/filterByCurrentUser(on='parameterValue')` | v1.0 | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Invoke-MgFilterEntitlementManagementAssignmentByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/availableAccessPackages/{id}/resourceRoleScopes` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application), EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) | Get-MgEntitlementManagementAvailableAccessPackageResourceRoleScope, Get-MgBetaEntitlementManagementAvailableAccessPackageResourceRoleScope |
| GET | `/identityGovernance/entitlementManagement/catalogs` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalog |
| POST | `/identityGovernance/entitlementManagement/catalogs` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementCatalog |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementCatalog |
| PATCH | `/identityGovernance/entitlementManagement/catalogs/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementCatalog |
| DELETE | `/identityGovernance/entitlementManagement/catalogs/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementCatalog |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/customWorkflowExtensions` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementCatalogCustomWorkflowExtension |
| POST | `/identityGovernance/entitlementManagement/catalogs/{id}/customWorkflowExtensions` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementCatalogCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/customWorkflowExtensions/{id}` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementCatalogCustomWorkflowExtension |
| PUT | `/identityGovernance/entitlementManagement/catalogs/{id}/customWorkflowExtensions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityGovernance/entitlementManagement/catalogs/{id}/customWorkflowExtensions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementCatalogCustomWorkflowExtension |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resourceRoles?$filter=(originSystem+eq+%27{id}%27+and+resource/id+eq+%27{id}%27)&$expand=resource` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementCatalogResourceRole |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resources` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementCatalogResource |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementCatalogResourceUploadSession |
| POST | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementCatalogResourceUploadSession |
| GET | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions/{id}` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementCatalogResourceUploadSession |
| PATCH | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementCatalogResourceUploadSession |
| DELETE | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementCatalogResourceUploadSession |
| POST | `/identityGovernance/entitlementManagement/catalogs/{id}/resources/{id}/uploadSessions/{id}/uploadFile` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgUploadEntitlementManagementCatalogResourceUploadSessionFile |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganization, Get-MgBetaEntitlementManagementConnectedOrganization |
| POST | `/identityGovernance/entitlementManagement/connectedOrganizations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementConnectedOrganization, New-MgBetaEntitlementManagementConnectedOrganization |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganization, Get-MgBetaEntitlementManagementConnectedOrganization |
| PATCH | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementConnectedOrganization, Update-MgBetaEntitlementManagementConnectedOrganization |
| DELETE | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementConnectedOrganization, Remove-MgBetaEntitlementManagementConnectedOrganization |
| POST | `/identitygovernance/entitlementmanagement/connectedorganizations/{id}/externalsponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/externalSponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganizationExternalSponsor, Get-MgBetaEntitlementManagementConnectedOrganizationExternalSponsor |
| DELETE | `/identitygovernance/entitlementmanagement/connectedorganizations/{id}/externalsponsors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/externalSponsors/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementConnectedOrganizationExternalSponsorDirectoryObjectByRef, Remove-MgBetaEntitlementManagementConnectedOrganizationExternalSponsorDirectoryObjectByRef |
| POST | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/externalSponsors/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementConnectedOrganizationExternalSponsorByRef, New-MgBetaEntitlementManagementConnectedOrganizationExternalSponsorByRef |
| POST | `/identitygovernance/entitlementmanagement/connectedorganizations/{id}/internalsponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/internalSponsors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementConnectedOrganizationInternalSponsor, Get-MgBetaEntitlementManagementConnectedOrganizationInternalSponsor |
| DELETE | `/identitygovernance/entitlementmanagement/connectedorganizations/{id}/internalsponsors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/internalSponsors/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementConnectedOrganizationInternalSponsorDirectoryObjectByRef, Remove-MgBetaEntitlementManagementConnectedOrganizationInternalSponsorDirectoryObjectByRef |
| POST | `/identityGovernance/entitlementManagement/connectedOrganizations/{id}/internalSponsors/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementConnectedOrganizationInternalSponsorByRef, New-MgBetaEntitlementManagementConnectedOrganizationInternalSponsorByRef |
| GET | `/identitygovernance/entitlementmanagement/controlconfigurations/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementControlConfiguration, Get-MgBetaEntitlementManagementControlConfiguration |
| PUT | `/identitygovernance/entitlementmanagement/controlconfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgEntitlementManagementControlConfiguration, Set-MgBetaEntitlementManagementControlConfiguration |
| GET | `/identityGovernance/entitlementManagement/controlConfigurations/endUserSettings` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| PUT | `/identityGovernance/entitlementManagement/controlConfigurations/endUserSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/controlConfigurations/entraIdProtectionRiskyUserApproval` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| PUT | `/identityGovernance/entitlementManagement/controlConfigurations/entraIdProtectionRiskyUserApproval` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/entitlementManagement/controlConfigurations/insiderRiskyUserApproval` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| PUT | `/identityGovernance/entitlementManagement/controlConfigurations/insiderRiskyUserApproval` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/{id}` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/{id}/request` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/filterbycurrentidentity(on={id})` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/{id}` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/{id}/approve` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/{id}/deny` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/filterbycurrentidentity(on={id})` | v1.0, beta | Delegated |  | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccesssessions` | v1.0, beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}` | v1.0, beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| DELETE | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}` | v1.0, beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}/clarify` | v1.0, beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}/submit` | v1.0, beta | Application, Delegated | Application | EntitlementMgmt-SubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identityGovernance/entitlementManagement/externalOriginResourceConnectors` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementExternalOriginResourceConnector, Get-MgBetaEntitlementManagementExternalOriginResourceConnector |
| POST | `/identityGovernance/entitlementManagement/externalOriginResourceConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementExternalOriginResourceConnector, New-MgBetaEntitlementManagementExternalOriginResourceConnector |
| GET | `/identityGovernance/entitlementManagement/externalOriginResourceConnectors/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementExternalOriginResourceConnector |
| PATCH | `/identityGovernance/entitlementManagement/externalOriginResourceConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementExternalOriginResourceConnector, Update-MgBetaEntitlementManagementExternalOriginResourceConnector |
| DELETE | `/identityGovernance/entitlementManagement/externalOriginResourceConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgEntitlementManagementExternalOriginResourceConnector, Remove-MgBetaEntitlementManagementExternalOriginResourceConnector |
| GET | `/identityGovernance/entitlementManagement/resourceRequests` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgEntitlementManagementResourceRequest |
| POST | `/identityGovernance/entitlementManagement/resourceRequests` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgEntitlementManagementResourceRequest |
| GET | `/identityGovernance/entitlementManagement/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementSetting, Get-MgBetaEntitlementManagementSetting |
| PATCH | `/identityGovernance/entitlementManagement/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementSetting, Update-MgBetaEntitlementManagementSetting |
| GET | `/identityGovernance/entitlementManagement/subjects(objectId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgEntitlementManagementSubjectByObjectId, Get-MgBetaEntitlementManagementSubjectByObjectId |
| PATCH | `/identityGovernance/entitlementManagement/subjects(objectId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgEntitlementManagementSubjectByObjectId, Update-MgBetaEntitlementManagementSubjectByObjectId |
| POST | `/identityGovernance/insights/accessDriftReport/microsoft.graph.downloadFile` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| POST | `/identityGovernance/insights/accessDriftReport/microsoft.graph.generateDownloadUri` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identityGovernance/insights/accessDriftSummary` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identityGovernance/insights/accessDriftSummary/{id}` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/identityGovernance/insights/accessDriftSummary/{id}/details` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `/me/identityGovernance/approverDelegate` | beta | Delegated |  | EntitlementManagement.Read.All (Delegated) |  |
| PUT | `/me/identityGovernance/approverDelegate` | beta | Delegated | Delegated |  |  |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Delegated |  | DeviceManagementRBAC.Read.All (Delegated) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| POST | `/roleManagement/directory/roleAssignments` | v1.0, beta | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application) | New-MgRoleManagementDirectoryRoleAssignment, New-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleAssignment, Get-MgBetaRoleManagementDirectoryRoleAssignment |
| DELETE | `/roleManagement/directory/roleAssignments/{id}` | v1.0, beta | Application, Delegated |  | RoleManagement.ReadWrite.Directory (Application) | Remove-MgRoleManagementDirectoryRoleAssignment, Remove-MgBetaRoleManagementDirectoryRoleAssignment |
| GET | `/roleManagement/directory/roleDefinitions` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/roleManagement/directory/roleDefinitions/{id}` | v1.0 | Application, Delegated |  | RoleManagement.Read.Directory (Application) | Get-MgRoleManagementDirectoryRoleDefinition |
| GET | `/rolemanagement/entitlementmanagement/roleassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| POST | `/rolemanagement/entitlementmanagement/roleassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgRoleManagementEntitlementManagementRoleAssignment, New-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roleassignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRoleManagementEntitlementManagementRoleAssignment, Get-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| DELETE | `/rolemanagement/entitlementmanagement/roleassignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgRoleManagementEntitlementManagementRoleAssignment, Remove-MgBetaRoleManagementEntitlementManagementRoleAssignment |
| GET | `/rolemanagement/entitlementmanagement/roledefinitions` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleDefinition, Get-MgBetaRoleManagementEntitlementManagementRoleDefinition |
| GET | `/rolemanagement/entitlementmanagement/roledefinitions/{id}` | v1.0, beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) | Get-MgRoleManagementEntitlementManagementRoleDefinition, Get-MgBetaRoleManagementEntitlementManagementRoleDefinition |
| CONTENT-TYPE: | `application/json` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `identityGovernance/entitlementManagement/accessPackageResourceEnvironments?$filter=originSystemeq'SharePointOnline'` | beta | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |
| GET | `identityGovernance/entitlementManagement/resourceEnvironments?$filter=originSystemeq'SharePointOnline'` | v1.0 | Application, Delegated |  | EntitlementManagement.Read.All (Application) |  |

## Data it exposes

- [accessDriftDetail](https://learn.microsoft.com/graph/api/resources/accessdriftdetail?view=graph-rest-1.0)
- [accessDriftReport](https://learn.microsoft.com/graph/api/resources/accessdriftreport?view=graph-rest-1.0)
- [accessDriftReportRequest](https://learn.microsoft.com/graph/api/resources/accessdriftreportrequest?view=graph-rest-1.0)
- [accessDriftSummary](https://learn.microsoft.com/graph/api/resources/accessdriftsummary?view=graph-rest-1.0)
- [accessPackage](https://learn.microsoft.com/graph/api/resources/accesspackage?view=graph-rest-1.0)
- [accessPackageAssignment](https://learn.microsoft.com/graph/api/resources/accesspackageassignment?view=graph-rest-1.0)
- [accesspackageassignment-accesspackageassignmentfilterbycurrentuseroptions](https://learn.microsoft.com/graph/api/resources/accesspackageassignment-accesspackageassignmentfilterbycurrentuseroptions?view=graph-rest-1.0)
- [accessPackageAssignmentApprovalSettings](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentapprovalsettings?view=graph-rest-1.0)
- [accessPackageAssignmentPolicy](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentpolicy?view=graph-rest-1.0)
- [accessPackageAssignmentRequest](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0)
- [accessPackageAssignmentRequestCallbackData](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestcallbackdata?view=graph-rest-1.0)
- [accesspackageassignmentrequestfilterbycurrentuseroptions](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestfilterbycurrentuseroptions?view=graph-rest-1.0)
- [accessPackageAssignmentRequestorSettings](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestorsettings?view=graph-rest-1.0)
- [accessPackageAssignmentRequestRequirements](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestrequirements?view=graph-rest-1.0)
- [accessPackageAssignmentRequestWorkflowExtension](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestworkflowextension?view=graph-rest-1.0)
- [accessPackageAssignmentResourceRole](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentresourcerole?view=graph-rest-1.0)
- [accessPackageAssignmentReviewSettings](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentreviewsettings?view=graph-rest-1.0)
- [accessPackageAssignmentWorkflowExtension](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentworkflowextension?view=graph-rest-1.0)
- [accessPackageCatalog](https://learn.microsoft.com/graph/api/resources/accesspackagecatalog?view=graph-rest-1.0)
- [notificationSettings](https://learn.microsoft.com/graph/api/resources/accesspackagenotificationsettings?view=graph-rest-1.0)
- [accessPackageQuestion](https://learn.microsoft.com/graph/api/resources/accesspackagequestion?view=graph-rest-1.0)
- [accessPackageResource](https://learn.microsoft.com/graph/api/resources/accesspackageresource?view=graph-rest-1.0)
- [accessPackageResourceEnvironment](https://learn.microsoft.com/graph/api/resources/accesspackageresourceenvironment?view=graph-rest-1.0)
- [accessPackageResourceRequest](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerequest?view=graph-rest-1.0)
- [accessPackageResourceRole](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerole?view=graph-rest-1.0)
- [accessPackageResourceRoleScope](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerolescope?view=graph-rest-1.0)
- [accessPackageResourceScope](https://learn.microsoft.com/graph/api/resources/accesspackageresourcescope?view=graph-rest-1.0)
- [accessPackageSubject](https://learn.microsoft.com/graph/api/resources/accesspackagesubject?view=graph-rest-1.0)
- [accessPackageSuggestion](https://learn.microsoft.com/graph/api/resources/accesspackagesuggestion?view=graph-rest-1.0)
- [approval](https://learn.microsoft.com/graph/api/resources/approval?view=graph-rest-1.0)
- [approvalSettings](https://learn.microsoft.com/graph/api/resources/approvalsettings?view=graph-rest-1.0)
- [approvalStage](https://learn.microsoft.com/graph/api/resources/approvalstage?view=graph-rest-1.0)
- [approvalStep](https://learn.microsoft.com/graph/api/resources/approvalstep?view=graph-rest-1.0)
- [approverDelegate](https://learn.microsoft.com/graph/api/resources/approverdelegate?view=graph-rest-1.0)
- [assignmentReviewSettings](https://learn.microsoft.com/graph/api/resources/assignmentreviewsettings?view=graph-rest-1.0)
- [availableAccessPackage](https://learn.microsoft.com/graph/api/resources/availableaccesspackage?view=graph-rest-1.0)
- [azureActiveDirectoryTenant](https://learn.microsoft.com/graph/api/resources/azureactivedirectorytenant?view=graph-rest-1.0)
- [connectedOrganization](https://learn.microsoft.com/graph/api/resources/connectedorganization?view=graph-rest-1.0)
- [connectionInfo](https://learn.microsoft.com/graph/api/resources/connectioninfo?view=graph-rest-1.0)
- [customaccesspackageworkflowextension](https://learn.microsoft.com/graph/api/resources/customaccesspackageworkflowextension?view=graph-rest-1.0)
- [customCalloutExtension](https://learn.microsoft.com/graph/api/resources/customcalloutextension?view=graph-rest-1.0)
- [customDataProvidedResource](https://learn.microsoft.com/graph/api/resources/customdataprovidedresource?view=graph-rest-1.0)
- [customDataProvidedResourceAccessReviewUploadSession](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourceaccessreviewuploadsession?view=graph-rest-1.0)
- [customDataProvidedResourceFile](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourcefile?view=graph-rest-1.0)
- [accessReviewContextData](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourcepayloads-accessreviewcontextdata?view=graph-rest-1.0)
- [data](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourcepayloads-data?view=graph-rest-1.0)
- [customDataProvidedResourceUploadSession](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourceuploadsession?view=graph-rest-1.0)
- [customDataProvidedResourceUploadSessionRequest](https://learn.microsoft.com/graph/api/resources/customdataprovidedresourceuploadsessionrequest?view=graph-rest-1.0)
- [customExtensionAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionauthenticationconfiguration?view=graph-rest-1.0)
- [customExtensionCallbackConfiguration](https://learn.microsoft.com/graph/api/resources/customextensioncallbackconfiguration?view=graph-rest-1.0)
- [customExtensionEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionendpointconfiguration?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [domainIdentitySource](https://learn.microsoft.com/graph/api/resources/domainidentitysource?view=graph-rest-1.0)
- [endUserSettings](https://learn.microsoft.com/graph/api/resources/endusersettings?view=graph-rest-1.0)
- [entitlementmanagement-overview](https://learn.microsoft.com/graph/api/resources/entitlementmanagement-overview?view=graph-rest-1.0)
- [entitlementManagementSettings](https://learn.microsoft.com/graph/api/resources/entitlementmanagementsettings?view=graph-rest-1.0)
- [entraIdProtectionRiskyUserApproval](https://learn.microsoft.com/graph/api/resources/entraidprotectionriskyuserapproval?view=graph-rest-1.0)
- [expirationPattern](https://learn.microsoft.com/graph/api/resources/expirationpattern?view=graph-rest-1.0)
- [externalDomainFederation](https://learn.microsoft.com/graph/api/resources/externaldomainfederation?view=graph-rest-1.0)
- [externalOriginResourceConnector](https://learn.microsoft.com/graph/api/resources/externaloriginresourceconnector?view=graph-rest-1.0)
- [externalSapAcConnectionInfo](https://learn.microsoft.com/graph/api/resources/externalsapacconnectioninfo?view=graph-rest-1.0)
- [externalSponsors](https://learn.microsoft.com/graph/api/resources/externalsponsors?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupMembers](https://learn.microsoft.com/graph/api/resources/groupmembers?view=graph-rest-1.0)
- [identitySource](https://learn.microsoft.com/graph/api/resources/identitysource?view=graph-rest-1.0)
- [insiderRiskyUserApproval](https://learn.microsoft.com/graph/api/resources/insiderriskyuserapproval?view=graph-rest-1.0)
- [internalSponsors](https://learn.microsoft.com/graph/api/resources/internalsponsors?view=graph-rest-1.0)
- [privilegedAccessGroupAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/privilegedaccessgroupassignmentschedulerequest?view=graph-rest-1.0)
- [privilegedidentitymanagement-for-groups-api-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagement-for-groups-api-overview?view=graph-rest-1.0)
- [privilegedidentitymanagementv3-overview](https://learn.microsoft.com/graph/api/resources/privilegedidentitymanagementv3-overview?view=graph-rest-1.0)
- [requestorSettings](https://learn.microsoft.com/graph/api/resources/requestorsettings?view=graph-rest-1.0)
- [requestSchedule](https://learn.microsoft.com/graph/api/resources/requestschedule?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [singleUser](https://learn.microsoft.com/graph/api/resources/singleuser?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subjectSet](https://learn.microsoft.com/graph/api/resources/subjectset?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentScheduleRequest](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentschedulerequest?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userSet](https://learn.microsoft.com/graph/api/resources/userset?view=graph-rest-1.0)
