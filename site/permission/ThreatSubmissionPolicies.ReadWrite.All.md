# ThreatSubmissionPolicies.ReadWrite.All

> 

Source: https://graphpermissions.merill.net/permission/ThreatSubmissionPolicies.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/security/threatSubmission/emailThreatSubmissionPolicies/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |

## Data it exposes

- [emailThreatSubmissionPolicy](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmissionpolicy?view=graph-rest-1.0)
