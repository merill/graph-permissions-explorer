# ThreatSubmission.ReadWrite.All

> Allows the app to read your organization's threat submissions and threat submission policies on behalf of the signed-in user. Also allows the app to create new threat submissions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatSubmission.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all of the organization's threat submissions
- Description: Allows the app to read your organization's threat submissions and threat submission policies without a signed-in user. Also allows the app to create new threat submissions without a signed-in user.
- ID: d72bdbf4-a59b-405c-8b04-5995895819ac
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all threat submissions
- Description: Allows the app to read your organization's threat submissions and threat submission policies on behalf of the signed-in user. Also allows the app to create new threat submissions on behalf of the signed-in user.
- ID: 8458e264-4eb9-4922-abe9-768d58f13c7f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/emailthreats/{id}/review` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatSubmission/emailThreats` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| POST | `/security/threatSubmission/emailThreats` | beta | Application, Delegated | Application |  | New-MgBetaSecurityThreatSubmissionEmailThreat |
| GET | `/security/threatSubmission/emailThreats/{id}` | beta | Application, Delegated |  | ThreatSubmission.Read.All (Application) | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| POST | `/security/threatSubmission/emailThreats/{id}/review` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatsubmission/emailthreatsubmissionpolicies` | beta | Application, Delegated |  | ThreatSubmission.Read.All (Application), ThreatSubmissionPolicy.ReadWrite.All (Delegated) | Get-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| GET | `/security/threatSubmission/emailThreatSubmissionPolicies/{id}` | beta | Application, Delegated |  | ThreatSubmission.Read.All (Application), ThreatSubmissionPolicy.ReadWrite.All (Delegated) | Get-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| GET | `/security/threatSubmission/fileThreats` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionFileThreat |
| POST | `/security/threatSubmission/fileThreats` | beta | Application, Delegated | Application |  | New-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/fileThreats/{id}` | beta | Application, Delegated |  | ThreatSubmission.Read.All (Application) | Get-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/urlThreats` | beta | Application, Delegated | Application |  | Get-MgBetaSecurityThreatSubmissionUrlThreat |
| POST | `/security/threatSubmission/urlThreats` | beta | Application, Delegated | Application |  | New-MgBetaSecurityThreatSubmissionUrlThreat |
| GET | `/security/threatSubmission/urlThreats/{id}` | beta | Application, Delegated |  | ThreatSubmission.Read.All (Application) | Get-MgBetaSecurityThreatSubmissionUrlThreat |
| GET | `security/threatSubmission/emailThreatSubmissionPolicies` | beta | Application, Delegated |  | ThreatSubmission.Read.All (Application), ThreatSubmissionPolicy.ReadWrite.All (Delegated) |  |

## Data it exposes

- [emailContentThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailcontentthreatsubmission?view=graph-rest-1.0)
- [emailThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmission?view=graph-rest-1.0)
- [emailThreatSubmissionPolicy](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmissionpolicy?view=graph-rest-1.0)
- [emailUrlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailurlthreatsubmission?view=graph-rest-1.0)
- [fileContentThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-filecontentthreatsubmission?view=graph-rest-1.0)
- [fileThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-filethreatsubmission?view=graph-rest-1.0)
- [fileUrlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-fileurlthreatsubmission?view=graph-rest-1.0)
- [threatSubmission](https://learn.microsoft.com/graph/api/resources/security-threatsubmission?view=graph-rest-1.0)
- [urlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-urlthreatsubmission?view=graph-rest-1.0)
