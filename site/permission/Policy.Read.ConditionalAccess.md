# Policy.Read.ConditionalAccess

> Allows the app to read your organization's conditional access policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.Read.ConditionalAccess.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read your organization's conditional access policies
- Description: Allows the app to read your organization's conditional access policies, without a signed-in user.
- ID: 37730810-e9ba-4e46-b07e-8ca78d182097
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's conditional access policies
- Description: Allows the app to read your organization's conditional access policies on behalf of the signed-in user.
- ID: 633e0fce-8c58-4cfb-9495-12bbd5a24f7c
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/conditionalAccess/authenticationContextClassReferences` | v1.0, beta | Application, Delegated |  | AuthenticationContext.Read.All (Application) | Get-MgIdentityConditionalAccessAuthenticationContextClassReference, Get-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| GET | `/identity/conditionalAccess/authenticationContextClassReferences/{id}` | v1.0, beta | Application, Delegated |  | AuthenticationContext.Read.All (Application) | Get-MgIdentityConditionalAccessAuthenticationContextClassReference, Get-MgBetaIdentityConditionalAccessAuthenticationContextClassReference |
| DELETE | `/identity/conditionalAccess/authenticationContextClassReferences/{id}` | v1.0, beta | Application, Delegated |  | AuthenticationContext.ReadWrite.All (Application) | Remove-MgBetaIdentityConditionalAccessAuthenticationContextClassReference, Remove-MgIdentityConditionalAccessAuthenticationContextClassReference |
| POST | `/identity/conditionalAccess/evaluate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Test-MgIdentityConditionalAccess, Test-MgBetaIdentityConditionalAccess |
| GET | `/identity/conditionalAccess/plans` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/plans/{id}/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/conditionalAccess/settings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/securitydefaults` | beta | Application, Delegated |  |  |  |
| GET | `/identity/securitydefaults/rules` | beta | Application, Delegated |  |  |  |
| GET | `/identity/securitydefaults/rules/{id}` | beta | Application, Delegated |  |  |  |

## Data it exposes

- [authenticationContextClassReference](https://learn.microsoft.com/graph/api/resources/authenticationcontextclassreference?view=graph-rest-1.0)
- [conditionalAccessPolicyPlan](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyplan?view=graph-rest-1.0)
- [conditionalAccessPolicyRule](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicyrule?view=graph-rest-1.0)
- [conditionalaccesssettings](https://learn.microsoft.com/graph/api/resources/conditionalaccesssettings?view=graph-rest-1.0)
- [signInConditions](https://learn.microsoft.com/graph/api/resources/signinconditions?view=graph-rest-1.0)
- [signInContext](https://learn.microsoft.com/graph/api/resources/signincontext?view=graph-rest-1.0)
- [signInIdentity](https://learn.microsoft.com/graph/api/resources/signinidentity?view=graph-rest-1.0)
- [whatIfAnalysisResult](https://learn.microsoft.com/graph/api/resources/whatifanalysisresult?view=graph-rest-1.0)
