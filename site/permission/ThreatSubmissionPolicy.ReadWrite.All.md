# ThreatSubmissionPolicy.ReadWrite.All

> Allows the app to read your organization's threat submission policies on behalf of the signed-in user. Also allows the app to create new threat submission policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatSubmissionPolicy.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all of the organization's threat submission policies
- Description: Allows the app to read your organization's threat submission policies without a signed-in user. Also allows the app to create new threat submission policies without a signed-in user.
- ID: 926a6798-b100-4a20-a22f-a4918f13951d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all threat submission policies
- Description: Allows the app to read your organization's threat submission policies on behalf of the signed-in user. Also allows the app to create new threat submission policies on behalf of the signed-in user.
- ID: 059e5840-5353-4c68-b1da-666a033fc5e8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/security/threatsubmission/emailthreatsubmissionpolices/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/threatsubmission/emailthreatsubmissionpolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| POST | `/security/threatSubmission/emailThreatSubmissionPolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| PATCH | `/security/threatsubmission/emailthreatsubmissionpolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| GET | `/security/threatSubmission/emailThreatSubmissionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| DELETE | `/security/threatSubmission/emailThreatSubmissionPolicies/{id}` | beta | Application | Application |  | Remove-MgBetaSecurityThreatSubmissionEmailThreatSubmissionPolicy |
| GET | `security/threatSubmission/emailThreatSubmissionPolicies` | beta | Application, Delegated | Delegated | ThreatSubmission.Read.All (Application) |  |
| PATCH | `security/threatSubmission/emailThreatSubmissionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [emailThreatSubmissionPolicy](https://learn.microsoft.com/graph/api/resources/security-emailthreatsubmissionpolicy?view=graph-rest-1.0)
