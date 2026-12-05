# DirectoryRecommendations.ReadWrite.All

> Allows the app to read and update Azure AD recommendations, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DirectoryRecommendations.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and update all Azure AD recommendations
- Description: Allows the app to read and update all Azure AD recommendations, without a signed-in user.
- ID: 0e9eea12-4f01-45f6-9b8d-3ea4c8144158
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update Azure AD recommendations
- Description: Allows the app to read and update Azure AD recommendations, on behalf of the signed-in user.
- ID: f37235e8-90a0-4189-93e2-e55b53867ccd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/directory/recommendationConfiguration` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectoryRecommendationConfiguration |
| GET | `/directory/recommendations` | beta | Application, Delegated |  | DirectoryRecommendations.Read.All (Application) | Get-MgBetaDirectoryRecommendation |
| GET | `/directory/recommendations/{id}` | beta | Application, Delegated |  | DirectoryRecommendations.Read.All (Application) | Get-MgBetaDirectoryRecommendation |
| POST | `/directory/recommendations/{id}/acceptRisk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaAcceptDirectoryRecommendationRisk |
| POST | `/directory/recommendations/{id}/addTag` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaDirectoryRecommendationTag |
| POST | `/directory/recommendations/{id}/applyAlternateMitigation` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaDirectoryRecommendationAlternateMitigation |
| POST | `/directory/recommendations/{id}/complete` | beta | Application, Delegated | Application, Delegated |  | Complete-MgBetaDirectoryRecommendation |
| POST | `/directory/recommendations/{id}/dismiss` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaDismissDirectoryRecommendation |
| GET | `/directory/recommendations/{id}/impactedResources` | beta | Application, Delegated |  | DirectoryRecommendations.Read.All (Application) | Get-MgBetaDirectoryRecommendationImpactedResource |
| GET | `/directory/recommendations/{id}/impactedResources/{id}` | beta | Application, Delegated |  | DirectoryRecommendations.Read.All (Application) | Get-MgBetaDirectoryRecommendationImpactedResource |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/acceptRisk` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaAcceptDirectoryRecommendationImpactedResourceRisk |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/addTag` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaDirectoryRecommendationImpactedResourceTag |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/applyAlternateMitigation` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaDirectoryRecommendationImpactedResourceAlternateMitigation |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/complete` | beta | Application, Delegated | Application, Delegated |  | Complete-MgBetaDirectoryRecommendationImpactedResource |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/dismiss` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaDismissDirectoryRecommendationImpactedResource |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/markPlanned` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkDirectoryRecommendationImpactedResourcePlanned |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/postpone` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaPostponeDirectoryRecommendationImpactedResource |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/reactivate` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaReactivateDirectoryRecommendationImpactedResource |
| POST | `/directory/recommendations/{id}/impactedResources/{id}/removeTag` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/directory/recommendations/{id}/impactedResources/addTag` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaBulkDirectoryRecommendationImpactedResourceTag |
| POST | `/directory/recommendations/{id}/impactedResources/removeTag` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaBulkDirectoryRecommendationImpactedResourceTag |
| POST | `/directory/recommendations/{id}/markPlanned` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaMarkDirectoryRecommendationPlanned |
| POST | `/directory/recommendations/{id}/postpone` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaPostponeDirectoryRecommendation |
| POST | `/directory/recommendations/{id}/reactivate` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaReactivateDirectoryRecommendation |
| POST | `/directory/recommendations/{id}/removeTag` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/recommendations/tenantSecureScores` | beta | Application, Delegated |  | DirectoryRecommendations.Read.All (Application) |  |

## Data it exposes

- [impactedResource](https://learn.microsoft.com/graph/api/resources/impactedresource?view=graph-rest-1.0)
- [recommendation](https://learn.microsoft.com/graph/api/resources/recommendation?view=graph-rest-1.0)
- [recommendationTag](https://learn.microsoft.com/graph/api/resources/recommendationtag?view=graph-rest-1.0)
- [secureScore](https://learn.microsoft.com/graph/api/resources/securescore?view=graph-rest-1.0)
- [tenantSecureScore](https://learn.microsoft.com/graph/api/resources/tenantsecurescore?view=graph-rest-1.0)
