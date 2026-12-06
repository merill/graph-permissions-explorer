# ThreatAssessment.ReadWrite.All

> Allows an app to read your organization's threat assessment requests on behalf of the signed-in user. Also allows the app to create new requests to assess threats received by your organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ThreatAssessment.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read and write threat assessment requests
- Description: Allows an app to read your organization's threat assessment requests on behalf of the signed-in user. Also allows the app to create new requests to assess threats received by your organization on behalf of the signed-in user.
- ID: cac97e40-6730-457d-ad8d-4852fddab7ad
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/informationProtection/threatAssessmentRequests` | v1.0, beta | Delegated | Delegated |  | Get-MgInformationProtectionThreatAssessmentRequest, Get-MgBetaInformationProtectionThreatAssessmentRequest |
| POST | `/informationProtection/threatAssessmentRequests` | v1.0, beta | Delegated | Delegated |  | New-MgInformationProtectionThreatAssessmentRequest, New-MgBetaInformationProtectionThreatAssessmentRequest |
| GET | `/informationProtection/threatAssessmentRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgInformationProtectionThreatAssessmentRequest, Get-MgBetaInformationProtectionThreatAssessmentRequest |

## Data it exposes

- [threatAssessmentRequest](https://learn.microsoft.com/graph/api/resources/threatassessmentrequest?view=graph-rest-1.0)
