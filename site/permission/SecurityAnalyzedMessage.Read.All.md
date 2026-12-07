# SecurityAnalyzedMessage.Read.All

> Read email metadata and security detection details on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/SecurityAnalyzedMessage.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read metadata and detection details for all emails in your organization
- Description: Read email metadata and security detection details, without a signed-in user.  
- ID: b48f7ac2-044d-4281-b02f-75db744d6f5f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read metadata and detection details for emails in your organization
- Description: Read email metadata and security detection details on behalf of the signed in user.
- ID: 53e6783e-b127-4a35-ab3a-6a52d80a9077
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/collaboration/analyzedEmails` | v1.0, beta | Application | Application |  | Get-MgSecurityCollaborationAnalyzedEmail, Get-MgBetaSecurityCollaborationAnalyzedEmail |
| GET | `/security/collaboration/analyzedEmails/{id}` | v1.0, beta | Application | Application |  | Get-MgSecurityCollaborationAnalyzedEmail, Get-MgBetaSecurityCollaborationAnalyzedEmail |
| GET | `/security/collaboration/verdictStatuses/{id}` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [analyzedEmail](https://learn.microsoft.com/graph/api/resources/security-analyzedemail?view=graph-rest-1.0)
