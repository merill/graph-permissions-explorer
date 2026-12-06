# RiskPreventionProviders.ReadWrite.All

> Allows the app to read and write your organization's risk prevention providers, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RiskPreventionProviders.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all identity risk prevention providers
- Description: Allows the app to read and write your organization's risk prevention providers, without a signed-in user.
- ID: 7fc7225d-eb37-4c39-90f3-a33a57cf1081
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write all identity risk prevention providers
- Description: Allows the app to read and write your organization's risk prevention providers, on behalf of the signed-in user.
- ID: 2a7babba-9623-4109-bc9c-79728cf3bb4f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/riskPrevention/fraudProtectionProviders` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionFraudProtectionProvider, Get-MgBetaIdentityRiskPreventionFraudProtectionProvider |
| POST | `/identity/riskPrevention/fraudProtectionProviders` | v1.0, beta | Delegated | Delegated |  | New-MgIdentityRiskPreventionFraudProtectionProvider, New-MgBetaIdentityRiskPreventionFraudProtectionProvider |
| GET | `/identity/riskPrevention/fraudProtectionProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionFraudProtectionProvider, Get-MgBetaIdentityRiskPreventionFraudProtectionProvider |
| PATCH | `/identity/riskPrevention/fraudProtectionProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityRiskPreventionFraudProtectionProvider, Update-MgBetaIdentityRiskPreventionFraudProtectionProvider |
| DELETE | `/identity/riskPrevention/fraudProtectionProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgIdentityRiskPreventionFraudProtectionProvider, Remove-MgBetaIdentityRiskPreventionFraudProtectionProvider |
| GET | `/identity/riskPrevention/webApplicationFirewallProviders` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionWebApplicationFirewallProvider, Get-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| POST | `/identity/riskPrevention/webApplicationFirewallProviders` | v1.0, beta | Delegated | Delegated |  | New-MgIdentityRiskPreventionWebApplicationFirewallProvider, New-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| GET | `/identity/riskPrevention/webApplicationFirewallProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionWebApplicationFirewallProvider, Get-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| PATCH | `/identity/riskPrevention/webApplicationFirewallProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityRiskPreventionWebApplicationFirewallProvider, Update-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| DELETE | `/identity/riskPrevention/webApplicationFirewallProviders/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgIdentityRiskPreventionWebApplicationFirewallProvider, Remove-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| POST | `/identity/riskPrevention/webApplicationFirewallProviders/{id}/verify` | v1.0, beta | Delegated | Delegated |  | Confirm-MgIdentityRiskPreventionWebApplicationFirewallProvider, Confirm-MgBetaIdentityRiskPreventionWebApplicationFirewallProvider |
| GET | `/identity/riskPrevention/webApplicationFirewallVerifications/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgIdentityRiskPreventionWebApplicationFirewallVerification, Get-MgBetaIdentityRiskPreventionWebApplicationFirewallVerification |
| DELETE | `/identity/riskPrevention/webApplicationFirewallVerifications/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgIdentityRiskPreventionWebApplicationFirewallVerification, Remove-MgBetaIdentityRiskPreventionWebApplicationFirewallVerification |

## Data it exposes

- [arkoseFraudProtectionProvider](https://learn.microsoft.com/graph/api/resources/arkosefraudprotectionprovider?view=graph-rest-1.0)
- [fraudProtectionProvider](https://learn.microsoft.com/graph/api/resources/fraudprotectionprovider?view=graph-rest-1.0)
- [humanSecurityFraudProtectionProvider](https://learn.microsoft.com/graph/api/resources/humansecurityfraudprotectionprovider?view=graph-rest-1.0)
- [webApplicationFirewallProvider](https://learn.microsoft.com/graph/api/resources/webapplicationfirewallprovider?view=graph-rest-1.0)
- [webApplicationFirewallVerificationModel](https://learn.microsoft.com/graph/api/resources/webapplicationfirewallverificationmodel?view=graph-rest-1.0)
