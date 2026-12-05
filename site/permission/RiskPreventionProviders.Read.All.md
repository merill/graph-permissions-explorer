# RiskPreventionProviders.Read.All

> Allows the app to read your organization's risk prevention providers, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RiskPreventionProviders.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all identity risk prevention providers
- Description: Allows the app to read your organization's risk prevention providers, without a signed-in user.
- ID: 2a6baefd-edea-4ff6-b24e-bebcaa27a50d
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all identity risk prevention providers
- Description: Allows the app to read your organization's risk prevention providers, on behalf of the signed-in user.
- ID: e197c06f-ae7b-4398-b0a2-89f76ebca159
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/riskPrevention/fraudProtectionProviders` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionFraudProtectionProvider, Get-MgBetaIdentityRiskPreventionFraudProtectionProvider |
| GET | `/identity/riskPrevention/fraudProtectionProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionFraudProtectionProvider, Get-MgBetaIdentityRiskPreventionFraudProtectionProvider |
| GET | `/identity/riskPrevention/webApplicationFirewallProviders` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionWebApplicationFirewallProvider, Get-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| GET | `/identity/riskPrevention/webApplicationFirewallProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionWebApplicationFirewallProvider, Get-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| POST | `/identity/riskPrevention/webApplicationFirewalls/verify` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/identity/riskPrevention/webApplicationFirewallVerifications` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionWebApplicationFirewallVerification, Get-MgBetaIdentityRiskPreventionWebApplicationFirewallVerification |
| GET | `/identity/riskPrevention/webApplicationFirewallVerifications/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionWebApplicationFirewallVerification, Get-MgBetaIdentityRiskPreventionWebApplicationFirewallVerification |

## Data it exposes

- [arkoseFraudProtectionProvider](https://learn.microsoft.com/graph/api/resources/arkosefraudprotectionprovider?view=graph-rest-1.0)
- [fraudProtectionProvider](https://learn.microsoft.com/graph/api/resources/fraudprotectionprovider?view=graph-rest-1.0)
- [humanSecurityFraudProtectionProvider](https://learn.microsoft.com/graph/api/resources/humansecurityfraudprotectionprovider?view=graph-rest-1.0)
- [webApplicationFirewallProvider](https://learn.microsoft.com/graph/api/resources/webapplicationfirewallprovider?view=graph-rest-1.0)
- [webApplicationFirewallVerificationModel](https://learn.microsoft.com/graph/api/resources/webapplicationfirewallverificationmodel?view=graph-rest-1.0)
