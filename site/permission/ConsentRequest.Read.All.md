# ConsentRequest.Read.All

> Allows the app to read consent requests and approvals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ConsentRequest.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all consent requests
- Description: Allows the app to read consent requests and approvals without a signed-in user.
- ID: 1260ad83-98fb-4785-abbb-d6cc1806fd41
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read consent requests
- Description: Allows the app to read consent requests and approvals on behalf of the signed-in user.
- ID: f3bfad56-966e-4590-a536-82ecf548ac1e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/appConsent/appConsentRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAppConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAppConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}/userConsentRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAppConsentRequestUserConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequestUserConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}/userConsentRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAppConsentRequestUserConsentRequest, Get-MgBetaIdentityGovernanceAppConsentRequestUserConsentRequest |
| GET | `/identityGovernance/appConsent/appConsentRequests/{id}/userConsentRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAppConsentRequestUserConsentRequestByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAppConsentRequestUserConsentRequestByCurrentUser |
| GET | `/identityGovernance/appConsent/appConsentRequests/filterByCurrentUser(on='parameterValue')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAppConsentRequestByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAppConsentRequestByCurrentUser |

## Data it exposes

- [appConsentRequest](https://learn.microsoft.com/graph/api/resources/appconsentrequest?view=graph-rest-1.0)
- [userConsentRequest](https://learn.microsoft.com/graph/api/resources/userconsentrequest?view=graph-rest-1.0)
