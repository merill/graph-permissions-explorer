# DirectoryRecommendations.Read.All

> Allows the app to read Azure AD recommendations, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DirectoryRecommendations.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all Azure AD recommendations
- Description: Allows the app to read all Azure AD recommendations, without a signed-in user.
- ID: ae73097b-cb2a-4447-b064-5d80f6093921
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Azure AD recommendations
- Description: Allows the app to read Azure AD recommendations, on behalf of the signed-in user.
- ID: 34d3bd24-f6a6-468c-b67c-0c365c1d6410
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/recommendationConfiguration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryRecommendationConfiguration |
| GET | `/directory/recommendations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryRecommendation |
| GET | `/directory/recommendations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryRecommendation |
| GET | `/directory/recommendations/{id}/impactedResources` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryRecommendationImpactedResource |
| GET | `/directory/recommendations/{id}/impactedResources/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryRecommendationImpactedResource |
| GET | `/directory/recommendations/tenantSecureScores` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [impactedResource](https://learn.microsoft.com/graph/api/resources/impactedresource?view=graph-rest-1.0)
- [recommendation](https://learn.microsoft.com/graph/api/resources/recommendation?view=graph-rest-1.0)
- [recommendationConfiguration](https://learn.microsoft.com/graph/api/resources/recommendationconfiguration?view=graph-rest-1.0)
- [secureScore](https://learn.microsoft.com/graph/api/resources/securescore?view=graph-rest-1.0)
- [tenantSecureScore](https://learn.microsoft.com/graph/api/resources/tenantsecurescore?view=graph-rest-1.0)
