# PartnerSecurity.ReadWrite.All

> Allows the app to read security alerts and update status of alerts of customer with CSP relationship on behalf of the partner signed-in user.

Source: https://graphpermissions.merill.net/permission/PartnerSecurity.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read security alerts and update status of security alerts of customer with CSP relationship
- Description: Allows the app to read security alerts and update status of alerts of customer with CSP relationship, without a signed-in user.
- ID: 04a2c935-5b4b-474a-be42-11f53111f271
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read security alerts and update status of security alerts of customer with CSP relationship
- Description: Allows the app to read security alerts and update status of alerts of customer with CSP relationship on behalf of the partner signed-in user.
- ID: 0cd2c1f6-94a1-4075-ab8c-0b1aff2e1ad5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/partner/securityAlerts` | beta | Application, Delegated |  | PartnerSecurity.Read.All (Application) | Get-MgBetaSecurityPartnerSecurityAlert |
| GET | `/security/partner/securityAlerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityAlert |
| PATCH | `/security/partner/securityAlerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityPartnerSecurityAlert |
| GET | `/security/partner/securityScore/requirements` | beta | Application, Delegated |  | PartnerSecurity.Read.All (Application) | Get-MgBetaSecurityPartnerSecurityScoreRequirement |
| GET | `/security/partner/securityScore/requirements/{id}` | beta | Application, Delegated |  | PartnerSecurity.Read.All (Application) | Get-MgBetaSecurityPartnerSecurityScoreRequirement |

## Data it exposes

- [partnerSecurityAlert](https://learn.microsoft.com/graph/api/resources/partner-security-partnersecurityalert?view=graph-rest-1.0)
- [securityRequirement](https://learn.microsoft.com/graph/api/resources/partner-security-securityrequirement?view=graph-rest-1.0)
