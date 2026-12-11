# SecurityAnalyzedMessage.ReadWrite.All

> Read email metadata, security detection details, and execute remediation actions like deleting an email, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/SecurityAnalyzedMessage.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read metadata, detection details, and execute remediation actions on all emails in your organization
- Description: Read email metadata and security detection details, and execute remediation actions like deleting an email, without a signed-in user.
- ID: 04c55753-2244-4c25-87fc-704ab82a4f69
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read metadata, detection details, and execute remediation actions on emails in your organization
- Description: Read email metadata, security detection details, and execute remediation actions like deleting an email, on behalf of the signed in user.
- ID: 48eb8c83-6e58-46e7-a6d3-8805822f5940
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/collaboration/analyzedEmails` | v1.0, beta | Application |  | SecurityAnalyzedMessage.Read.All (Application) | Get-MgSecurityCollaborationAnalyzedEmail, Get-MgBetaSecurityCollaborationAnalyzedEmail |
| GET | `/security/collaboration/analyzedEmails/{id}` | v1.0, beta | Application |  | SecurityAnalyzedMessage.Read.All (Application) | Get-MgSecurityCollaborationAnalyzedEmail, Get-MgBetaSecurityCollaborationAnalyzedEmail |
| POST | `/security/collaboration/analyzedEmails/remediate` | v1.0, beta | Application | Application |  | Invoke-MgRemediateSecurityCollaborationAnalyzedEmail, Invoke-MgBetaRemediateSecurityCollaborationAnalyzedEmail |
| POST | `/security/collaboration/analyzedEmails/setVerdict` | v1.0, beta | Application | Application |  |  |
| GET | `/security/collaboration/verdictStatuses/{id}` | v1.0, beta | Application |  | SecurityAnalyzedMessage.Read.All (Application) |  |

## Data it exposes

- [analyzedEmail](https://learn.microsoft.com/graph/api/resources/security-analyzedemail?view=graph-rest-1.0)
