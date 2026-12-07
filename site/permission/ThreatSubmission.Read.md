# ThreatSubmission.Read

> Allows the app to read the threat submissions and threat submission policies owned by the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatSubmission.Read.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read threat submissions
- Description: Allows the app to read the threat submissions and threat submission policies owned by the signed-in user.
- ID: fd5353c6-26dd-449f-a565-c4e16b9fce78
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/threatSubmission/emailThreats` | beta | Delegated | Delegated |  | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| GET | `/security/threatSubmission/emailThreats/{id}` | beta | Delegated | Delegated |  | Get-MgBetaSecurityThreatSubmissionEmailThreat |
| GET | `/security/threatSubmission/fileThreats` | beta | Delegated | Delegated |  | Get-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/fileThreats/{id}` | beta | Delegated | Delegated |  | Get-MgBetaSecurityThreatSubmissionFileThreat |
| GET | `/security/threatSubmission/urlThreats` | beta | Delegated | Delegated |  | Get-MgBetaSecurityThreatSubmissionUrlThreat |
| GET | `/security/threatSubmission/urlThreats/{id}` | beta | Delegated | Delegated |  | Get-MgBetaSecurityThreatSubmissionUrlThreat |

## Data it exposes

- [emailThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmission?view=graph-rest-1.0)
- [fileThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-filethreatsubmission?view=graph-rest-1.0)
- [urlThreatSubmission](https://learn.microsoft.com/graph/api/resources/security-urlthreatsubmission?view=graph-rest-1.0)
