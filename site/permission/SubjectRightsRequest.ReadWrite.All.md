# SubjectRightsRequest.ReadWrite.All

> Allows the app to read and write subject rights requests on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/SubjectRightsRequest.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all subject rights requests
- Description: Allows the app to read and write subject rights requests without a signed in user.
- ID: 8387eaa4-1a3c-41f5-b261-f888138e6041
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write subject rights requests
- Description: Allows the app to read and write subject rights requests on behalf of the signed-in user
- ID: 2b8fcc74-bce1-4ae3-a0e8-60c53739299d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (20)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/privacy/subjectRightsRequests` | v1.0, beta | Delegated | Delegated |  | Get-MgPrivacySubjectRightsRequest, Get-MgBetaPrivacySubjectRightsRequest |
| POST | `/privacy/subjectRightsRequests` | v1.0, beta | Delegated | Delegated |  | New-MgPrivacySubjectRightsRequest, New-MgBetaPrivacySubjectRightsRequest |
| GET | `/privacy/subjectrightsrequests{id}/getfinalreport` | beta | Delegated |  | SubjectRightsRequest.Read.All (Delegated) |  |
| GET | `/privacy/subjectRightsRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPrivacySubjectRightsRequest, Get-MgBetaPrivacySubjectRightsRequest |
| PATCH | `/privacy/subjectRightsRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgPrivacySubjectRightsRequest, Update-MgBetaPrivacySubjectRightsRequest |
| GET | `/privacy/subjectRightsRequests/{id}/getFinalAttachment` | v1.0, beta | Delegated |  | SubjectRightsRequest.Read.All (Delegated) | Get-MgPrivacySubjectRightsRequestFinalAttachment, Get-MgBetaPrivacySubjectRightsRequestFinalAttachment |
| GET | `/privacy/subjectRightsRequests/{id}/getFinalReport` | beta | Delegated |  | SubjectRightsRequest.Read.All (Delegated) | Get-MgBetaPrivacySubjectRightsRequestFinalReport |
| GET | `/privacy/subjectRightsRequests/{id}/notes` | v1.0, beta | Delegated | Delegated |  | Get-MgPrivacySubjectRightsRequestNote, Get-MgBetaPrivacySubjectRightsRequestNote |
| POST | `/privacy/subjectRightsRequests/{id}/notes` | v1.0, beta | Delegated | Delegated |  | New-MgPrivacySubjectRightsRequestNote, New-MgBetaPrivacySubjectRightsRequestNote |
| GET | `/privacy/subjectRightsRequests/4EF5E3E6-545B-4B5F-A8B4-FF4F9980D7A9/getFinalReport` | v1.0 | Delegated |  | SubjectRightsRequest.Read.All (Delegated) |  |
| GET | `/security/subjectRightsRequests` | v1.0, beta | Delegated | Delegated |  | Get-MgSecuritySubjectRightsRequest, Get-MgBetaSecuritySubjectRightsRequest |
| POST | `/security/subjectRightsRequests` | v1.0, beta | Delegated | Delegated |  | New-MgSecuritySubjectRightsRequest, New-MgBetaSecuritySubjectRightsRequest |
| GET | `/security/subjectrightsrequests{id}/getfinalreport` | beta | Delegated |  | SubjectRightsRequest.Read.All (Delegated) |  |
| GET | `/security/subjectRightsRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSecuritySubjectRightsRequest, Get-MgBetaSecuritySubjectRightsRequest |
| PATCH | `/security/subjectRightsRequests/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgSecuritySubjectRightsRequest, Update-MgBetaSecuritySubjectRightsRequest |
| GET | `/security/subjectRightsRequests/{id}/getFinalAttachment` | v1.0, beta | Delegated |  | SubjectRightsRequest.Read.All (Delegated) | Get-MgSecuritySubjectRightsRequestFinalAttachment, Get-MgBetaSecuritySubjectRightsRequestFinalAttachment |
| GET | `/security/subjectRightsRequests/{id}/getFinalReport` | beta | Delegated |  | SubjectRightsRequest.Read.All (Delegated) | Get-MgBetaSecuritySubjectRightsRequestFinalReport |
| GET | `/security/subjectRightsRequests/{id}/notes` | v1.0, beta | Delegated | Delegated |  | Get-MgSecuritySubjectRightsRequestNote, Get-MgBetaSecuritySubjectRightsRequestNote |
| POST | `/security/subjectRightsRequests/{id}/notes` | v1.0, beta | Delegated | Delegated |  | New-MgSecuritySubjectRightsRequestNote, New-MgBetaSecuritySubjectRightsRequestNote |
| GET | `/security/subjectRightsRequests/4EF5E3E6-545B-4B5F-A8B4-FF4F9980D7A9/getFinalReport` | v1.0 | Delegated |  | SubjectRightsRequest.Read.All (Delegated) |  |

## Data it exposes

- [authoredNote](https://learn.microsoft.com/graph/api/resources/authorednote?view=graph-rest-1.0)
- [dataSubject](https://learn.microsoft.com/graph/api/resources/datasubject?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [subjectRightsRequestMailboxLocation](https://learn.microsoft.com/graph/api/resources/subjectrightsrequestmailboxlocation?view=graph-rest-1.0)
- [subjectRightsRequestSiteLocation](https://learn.microsoft.com/graph/api/resources/subjectrightsrequestsitelocation?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
