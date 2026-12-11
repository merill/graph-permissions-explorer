# ThreatSubmission.Read.All

> Allows the app to read your organization's threat submissions and threat submission policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatSubmission.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all of the organization's threat submissions
- Description: Allows the app to read your organization's threat submissions and to view threat submission policies without a signed-in user.
- ID: 86632667-cd15-4845-ad89-48a88e8412e1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all threat submissions
- Description: Allows the app to read your organization's threat submissions and threat submission policies on behalf of the signed-in user.
- ID: 7083913a-4966-44b6-9886-c5822a5fd910
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/threatSubmission/emailThreats` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| GET | `/security/threatSubmission/emailThreats/{id}` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| GET | `/security/threatsubmission/emailthreatsubmissionpolicies` | beta | Application, Delegated | Application | ThreatSubmissionPolicy.ReadWrite.All (Delegated) | Get-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| GET | `/security/threatSubmission/emailThreatSubmissionPolicies/{id}` | beta | Application, Delegated | Application | ThreatSubmissionPolicy.ReadWrite.All (Delegated) | Get-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| GET | `/security/threatSubmission/fileThreats` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/fileThreats/{id}` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/urlThreats` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionUrlThreat |
| GET | `/security/threatSubmission/urlThreats/{id}` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionUrlThreat |
| GET | `security/threatSubmission/emailThreatSubmissionPolicies` | beta | Application, Delegated | Application | ThreatSubmissionPolicy.ReadWrite.All (Delegated) |  |

## Data it exposes

- [emailThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmission?view=graph-rest-1.0)
- [emailThreatSubmissionPolicy](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmissionpolicy?view=graph-rest-1.0)
- [fileThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-filethreatsubmission?view=graph-rest-1.0)
- [urlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-urlthreatsubmission?view=graph-rest-1.0)
