# EntitlementMgmt-SubjectAccess.ReadWrite

> Allows the app to manage self-service entitlement management resources on behalf of the signed-in user. This includes operations such as requesting access and approving access of others.

Source: https://graphpermissions.merill.net/permission/EntitlementMgmt-SubjectAccess.ReadWrite.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write your entitlement management access
- Description: Allows the app to manage self-service entitlement management resources on behalf of the signed-in user. This includes operations such as requesting access and approving access of others.
- ID: e9fdcbbb-8807-410f-b9ec-8d5468c7c2ac
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (25)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests` | beta | Delegated | Delegated |  | New-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/{id}/cancel` | beta | Delegated | Delegated |  | Stop-MgBetaEntitlementManagementAccessPackageAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignmentRequests/filterByCurrentUser(on='parameterValue')` | beta | Delegated | Delegated |  | Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentRequestByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageAssignments/filterByCurrentUser(on='parameterValue')` | beta | Delegated | Delegated |  | Invoke-MgBetaFilterEntitlementManagementAccessPackageAssignmentByCurrentUser |
| POST | `/identityGovernance/entitlementManagement/accessPackages/{id}/getApplicablePolicyRequirements` | v1.0, beta | Delegated | Delegated |  | Get-MgEntitlementManagementAccessPackageApplicablePolicyRequirement, Get-MgBetaEntitlementManagementAccessPackageApplicablePolicyRequirement |
| GET | `/identityGovernance/entitlementManagement/accessPackages/filterByCurrentUser(on='allowedRequestor')` | v1.0, beta | Delegated | Delegated |  | Invoke-MgFilterEntitlementManagementAccessPackageByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAccessPackageByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageSuggestions/filterByCurrentUser(on='{id}')` | v1.0 | Delegated | Delegated |  | Invoke-MgFilterEntitlementManagementAccessPackageSuggestionByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/accessPackageSuggestions/filterByCurrentUser(on={id})` | beta | Delegated | Delegated |  | Invoke-MgBetaFilterEntitlementManagementAccessPackageSuggestionByCurrentUser |
| POST | `/identityGovernance/entitlementManagement/assignmentRequests` | v1.0, beta | Delegated | Delegated |  | New-MgEntitlementManagementAssignmentRequest, New-MgBetaEntitlementManagementAssignmentRequest |
| POST | `/identityGovernance/entitlementManagement/assignmentRequests/{id}/cancel` | v1.0, beta | Delegated | Delegated |  | Stop-MgEntitlementManagementAssignmentRequest, Stop-MgBetaEntitlementManagementAssignmentRequest |
| GET | `/identityGovernance/entitlementManagement/assignmentRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Delegated | Delegated |  | Invoke-MgFilterEntitlementManagementAssignmentRequestByCurrentUser, Invoke-MgBetaFilterEntitlementManagementAssignmentRequestByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/assignments/filterByCurrentUser(on='parameterValue')` | v1.0 | Delegated | Delegated |  | Invoke-MgFilterEntitlementManagementAssignmentByCurrentUser |
| GET | `/identityGovernance/entitlementManagement/availableAccessPackages/{id}/resourceRoleScopes` | v1.0, beta | Delegated | Delegated |  | Get-MgEntitlementManagementAvailableAccessPackageResourceRoleScope, Get-MgBetaEntitlementManagementAvailableAccessPackageResourceRoleScope |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/{id}/request` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessassignments/filterbycurrentidentity(on={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/{id}/approve` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/{id}/deny` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccessrequests/filterbycurrentidentity(on={id})` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccesssessions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}/clarify` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/entitlementmanagement/dynamicaccesssessions/{id}/submit` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [accessPackage](https://learn.microsoft.com/graph/api/resources/accesspackage?view=graph-rest-1.0)
- [accessPackageAssignment](https://learn.microsoft.com/graph/api/resources/accesspackageassignment?view=graph-rest-1.0)
- [accesspackageassignment-accesspackageassignmentfilterbycurrentuseroptions](https://learn.microsoft.com/graph/api/resources/accesspackageassignment-accesspackageassignmentfilterbycurrentuseroptions?view=graph-rest-1.0)
- [accessPackageAssignmentPolicy](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentpolicy?view=graph-rest-1.0)
- [accessPackageAssignmentRequest](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0)
- [accesspackageassignmentrequestfilterbycurrentuseroptions](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestfilterbycurrentuseroptions?view=graph-rest-1.0)
- [accessPackageAssignmentRequestRequirements](https://learn.microsoft.com/graph/api/resources/accesspackageassignmentrequestrequirements?view=graph-rest-1.0)
- [accessPackageResourceRoleScope](https://learn.microsoft.com/graph/api/resources/accesspackageresourcerolescope?view=graph-rest-1.0)
- [accessPackageSubject](https://learn.microsoft.com/graph/api/resources/accesspackagesubject?view=graph-rest-1.0)
- [accessPackageSuggestion](https://learn.microsoft.com/graph/api/resources/accesspackagesuggestion?view=graph-rest-1.0)
- [availableAccessPackage](https://learn.microsoft.com/graph/api/resources/availableaccesspackage?view=graph-rest-1.0)
- [entitlementmanagement-overview](https://learn.microsoft.com/graph/api/resources/entitlementmanagement-overview?view=graph-rest-1.0)
