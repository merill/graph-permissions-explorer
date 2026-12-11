# ConsentRequest.ReadWrite.All

> Allows the app to read app consent requests and approvals, and deny or approve those requests on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ConsentRequest.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all consent requests
- Description: Allows the app to read app consent requests and approvals, and deny or approve those requests without a signed-in user.
- ID: 9f1b81a7-0223-4428-bfa4-0bcb5535f27d
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write consent requests
- Description: Allows the app to read app consent requests and approvals, and deny or approve those requests on behalf of the signed-in user.
- ID: 497d9dfa-3bd1-481a-baab-90895e54568c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/appConsent/appConsentRequests` | v1.0, beta | Application, Delegated |  | ConsentRequest.Read.All (Application) | Get-MgIdentityGovernanceAppConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}` | v1.0, beta | Application, Delegated |  | ConsentRequest.Read.All (Application) | Get-MgIdentityGovernanceAppConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}/userConsentRequests` | v1.0, beta | Application, Delegated |  | ConsentRequest.Read.All (Application) | Get-MgIdentityGovernanceAppConsentRequestUserConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequestUserConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}/userConsentRequests/{id}` | v1.0, beta | Application, Delegated |  | ConsentRequest.Read.All (Application) | Get-MgIdentityGovernanceAppConsentRequestUserConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequestUserConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}/userConsentRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated |  | ConsentRequest.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAppConsentRequestUserConsentRequestByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAppConsentRequestUserConsentRequestByCurrentUser |
| GET | `/identityGovernance/appConsent/appConsentRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated |  | ConsentRequest.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAppConsentRequestByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAppConsentRequestByCurrentUser |

## Data it exposes

- [appConsentRequest](https://learn.microsoft.com/graph/api/resources/appconsentrequest?view=graph-rest-1.0)
- [userConsentRequest](https://learn.microsoft.com/graph/api/resources/userconsentrequest?view=graph-rest-1.0)
