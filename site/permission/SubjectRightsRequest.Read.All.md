# SubjectRightsRequest.Read.All

> Allows the app to read subject rights requests on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/SubjectRightsRequest.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all subject rights requests
- Description: Allows the app to read subject rights requests without a signed-in user.
- ID: ee1460f0-368b-4153-870a-4e1ca7e72c42
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read subject rights requests
- Description: Allows the app to read subject rights requests on behalf of the signed-in user
- ID: 9c3af74c-fd0f-4db4-b17a-71939e2a9d77
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/privacy/subjectRightsRequests` | v1.0, beta | Delegated | Delegated |  | Get-MgPrivacySubjectRightsRequest, Get-MgBetaPrivacySubjectRightsRequest |
| GET | `/privacy/subjectrightsrequests{id}/getfinalreport` | beta | Delegated | Delegated |  |  |
| GET | `/privacy/subjectRightsRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPrivacySubjectRightsRequest, Get-MgBetaPrivacySubjectRightsRequest |
| GET | `/privacy/subjectRightsRequests/{id}/getFinalAttachment` | v1.0, beta | Delegated | Delegated |  | Get-MgPrivacySubjectRightsRequestFinalAttachment, Get-MgBetaPrivacySubjectRightsRequestFinalAttachment |
| GET | `/privacy/subjectRightsRequests/{id}/getFinalReport` | beta | Delegated | Delegated |  | Get-MgBetaPrivacySubjectRightsRequestFinalReport |
| GET | `/privacy/subjectRightsRequests/{id}/notes` | v1.0, beta | Delegated | Delegated |  | Get-MgPrivacySubjectRightsRequestNote, Get-MgBetaPrivacySubjectRightsRequestNote |
| GET | `/privacy/subjectRightsRequests/4EF5E3E6-545B-4B5F-A8B4-FF4F9980D7A9/getFinalReport` | v1.0 | Delegated | Delegated |  |  |
| GET | `/security/subjectRightsRequests` | v1.0, beta | Delegated | Delegated |  | Get-MgSecuritySubjectRightsRequest, Get-MgBetaSecuritySubjectRightsRequest |
| GET | `/security/subjectrightsrequests{id}/getfinalreport` | beta | Delegated | Delegated |  |  |
| GET | `/security/subjectRightsRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSecuritySubjectRightsRequest, Get-MgBetaSecuritySubjectRightsRequest |
| GET | `/security/subjectRightsRequests/{id}/getFinalAttachment` | v1.0, beta | Delegated | Delegated |  | Get-MgSecuritySubjectRightsRequestFinalAttachment, Get-MgBetaSecuritySubjectRightsRequestFinalAttachment |
| GET | `/security/subjectRightsRequests/{id}/getFinalReport` | beta | Delegated | Delegated |  | Get-MgBetaSecuritySubjectRightsRequestFinalReport |
| GET | `/security/subjectRightsRequests/{id}/notes` | v1.0, beta | Delegated | Delegated |  | Get-MgSecuritySubjectRightsRequestNote, Get-MgBetaSecuritySubjectRightsRequestNote |
| GET | `/security/subjectRightsRequests/4EF5E3E6-545B-4B5F-A8B4-FF4F9980D7A9/getFinalReport` | v1.0 | Delegated | Delegated |  |  |

## Data it exposes

- [authoredNote](https://learn.microsoft.com/graph/api/resources/authorednote?view=graph-rest-1.0)
