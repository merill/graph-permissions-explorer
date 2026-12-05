# PartnerSecurity.Read.All

> Allows the app to read security alerts of customer with CSP relationship on behalf of the partner signed-in user.

Source: https://graphpermissions.merill.net/permission/PartnerSecurity.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read security alerts of customer with CSP relationship
- Description: Allows the app to read security alerts of customer with CSP relationship, without a signed-in user.
- ID: 21ffa320-2e7f-47d3-a466-7ff04d2dd68d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read security alerts of customer with CSP relationship
- Description: Allows the app to read security alerts of customer with CSP relationship on behalf of the partner signed-in user.
- ID: 5567b981-0bf1-4796-9038-0648b46e116d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/partner/securityAlerts` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityAlert |
| GET | `/security/partner/securityAlerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityAlert |
| GET | `/security/partner/securityScore` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityScore |
| GET | `/security/partner/securityScore/customerInsights` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityScoreCustomerInsight |
| GET | `/security/partner/securityScore/history` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityScoreHistory |
| GET | `/security/partner/securityScore/history/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityScoreHistory |
| GET | `/security/partner/securityScore/requirements` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityScoreRequirement |
| GET | `/security/partner/securityScore/requirements/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityPartnerSecurityScoreRequirement |

## Data it exposes

- [customerInsight](https://learn.microsoft.com/graph/api/resources/partner-security-customerinsight?view=graph-rest-1.0)
- [partnerSecurityAlert](https://learn.microsoft.com/graph/api/resources/partner-security-partnersecurityalert?view=graph-rest-1.0)
- [partnerSecurityScore](https://learn.microsoft.com/graph/api/resources/partner-security-partnersecurityscore?view=graph-rest-1.0)
- [securityRequirement](https://learn.microsoft.com/graph/api/resources/partner-security-securityrequirement?view=graph-rest-1.0)
- [securityScoreHistory](https://learn.microsoft.com/graph/api/resources/partner-security-securityscorehistory?view=graph-rest-1.0)
