# ThreatSubmission.ReadWrite

> Allows the app to read the threat submissions and threat submission policies owned by the signed-in user. Also allows the app to create new threat submissions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatSubmission.ReadWrite.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write threat submissions
- Description: Allows the app to read the threat submissions and threat submission policies owned by the signed-in user. Also allows the app to create new threat submissions on behalf of the signed-in user.
- ID: 68a3156e-46c9-443c-b85c-921397f082b5
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/threatSubmission/emailThreats` | beta | Delegated |  | ThreatSubmission.Read (Delegated) | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| POST | `/security/threatSubmission/emailThreats` | beta | Delegated | Delegated |  | New-MgBetaSecurityThreatSubmissionEmailThreat |
| GET | `/security/threatSubmission/emailThreats/{id}` | beta | Delegated |  | ThreatSubmission.Read (Delegated) | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| GET | `/security/threatSubmission/fileThreats` | beta | Delegated |  | ThreatSubmission.Read (Delegated) | Get-MgBetaSecurityThreatSubmissionFileThreat |
| POST | `/security/threatSubmission/fileThreats` | beta | Delegated | Delegated |  | New-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/fileThreats/{id}` | beta | Delegated |  | ThreatSubmission.Read (Delegated) | Get-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/urlThreats` | beta | Delegated |  | ThreatSubmission.Read (Delegated) | Get-MgBetaSecurityThreatSubmissionUrlThreat |
| POST | `/security/threatSubmission/urlThreats` | beta | Delegated | Delegated |  | New-MgBetaSecurityThreatSubmissionUrlThreat |
| GET | `/security/threatSubmission/urlThreats/{id}` | beta | Delegated |  | ThreatSubmission.Read (Delegated) | Get-MgBetaSecurityThreatSubmissionUrlThreat |

## Data it exposes

- [emailContentThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailcontentthreatsubmission?view=graph-rest-1.0)
- [emailThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmission?view=graph-rest-1.0)
- [emailUrlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailurlthreatsubmission?view=graph-rest-1.0)
- [fileContentThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-filecontentthreatsubmission?view=graph-rest-1.0)
- [fileThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-filethreatsubmission?view=graph-rest-1.0)
- [fileUrlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-fileurlthreatsubmission?view=graph-rest-1.0)
- [threatSubmission](https://learn.microsoft.com/graph/api/resources/security-threatsubmission?view=graph-rest-1.0)
- [urlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-urlthreatsubmission?view=graph-rest-1.0)
