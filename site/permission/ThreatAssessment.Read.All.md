# ThreatAssessment.Read.All

> Allows an app to read your organization's threat assessment requests, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatAssessment.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read threat assessment requests
- Description: Allows an app to read your organization's threat assessment requests, without a signed-in user.
- ID: f8f035bb-2cce-47fb-8bf5-7baf3ecbee48
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/informationProtection/threatAssessmentRequests` | v1.0, beta | Application | Application |  | Get-MgInformationProtectionThreatAssessmentRequest, Get-MgBetaInformationProtectionThreatAssessmentRequest |
| GET | `/informationProtection/threatAssessmentRequests/{id}` | v1.0, beta | Application | Application |  | Get-MgInformationProtectionThreatAssessmentRequest, Get-MgBetaInformationProtectionThreatAssessmentRequest |

## Data it exposes

- [threatAssessmentRequest](https://learn.microsoft.com/graph/api/resources/threatassessmentrequest?view=graph-rest-1.0)
