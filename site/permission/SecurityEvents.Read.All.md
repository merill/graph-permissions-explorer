# SecurityEvents.Read.All

> Allows the app to read your organization’s security events on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityEvents.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read your organization’s security events
- Description: Allows the app to read your organization’s security events without a signed-in user.
- ID: bf394140-e372-4bf9-a898-299cfc7564e5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization’s security events
- Description: Allows the app to read your organization’s security events on behalf of the signed-in user.
- ID: 64733abd-851e-478a-bffb-e47a14b18235
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/alerts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'&{id}eq'{id}'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'&$top=5` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts?$filter={id}eq'{id}'and{id}eq'{id}'` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlert |
| GET | `/security/alerts?$top=1` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/alerts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlert, Get-MgBetaSecurityAlert |
| GET | `/security/secureScoreControlProfiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScoreControlProfile, Get-MgBetaSecuritySecureScoreControlProfile |
| GET | `/security/secureScoreControlProfiles?$filter={id}eq'{id}'` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScoreControlProfile |
| GET | `/security/secureScoreControlProfiles?$top=1` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScoreControlProfile |
| GET | `/security/secureScoreControlProfiles/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScoreControlProfile |
| GET | `/security/secureScores` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScore, Get-MgBetaSecuritySecureScore |
| GET | `/security/secureScores?$filter={id}eq'{id}'` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScore |
| GET | `/security/secureScores?$top=1` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScore |
| GET | `/security/secureScores?$top=1&$skip=7` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScore |
| GET | `/security/secureScores/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSecuritySecureScore |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [secureScore](https://learn.microsoft.com/graph/api/resources/securescore?view=graph-rest-1.0)
- [secureScoreControlProfile](https://learn.microsoft.com/graph/api/resources/securescorecontrolprofile?view=graph-rest-1.0)
- [secureScoreControlProfile](https://learn.microsoft.com/graph/api/resources/securescorecontrolprofiles?view=graph-rest-1.0)
- [security-error-codes](https://learn.microsoft.com/graph/api/resources/security-error-codes?view=graph-rest-1.0)
