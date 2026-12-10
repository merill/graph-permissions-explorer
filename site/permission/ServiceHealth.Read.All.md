# ServiceHealth.Read.All

> Allows the app to read your tenant's service health information on behalf of the signed-in user. Health information may include service issues or service health overviews.

Source: https://graphpermissions.merill.net/permission/ServiceHealth.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read service health
- Description: Allows the app to read your tenant's service health information, without a signed-in user. Health information may include service issues or service health overviews.
- ID: 79c261e0-fe76-4144-aad5-bdc68fbe4037
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read service health
- Description: Allows the app to read your tenant's service health information on behalf of the signed-in user. Health information may include service issues or service health overviews.
- ID: 55896846-df78-47a7-aa94-8d3d4442ca7f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/serviceAnnouncement/healthOverviews` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementHealthOverview, Get-MgBetaServiceAnnouncementHealthOverview |
| GET | `/admin/serviceAnnouncement/healthOverviews/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementHealthOverview, Get-MgBetaServiceAnnouncementHealthOverview |
| GET | `/admin/serviceAnnouncement/issues` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementIssue, Get-MgBetaServiceAnnouncementIssue |
| GET | `/admin/serviceAnnouncement/issues/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementIssue, Get-MgBetaServiceAnnouncementIssue |
| GET | `/admin/serviceAnnouncement/issues/{id}/incidentReport` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReportServiceAnnouncementIssueIncident, Invoke-MgBetaReportServiceAnnouncementIssueIncident |

## Data it exposes

- [serviceHealth](https://learn.microsoft.com/graph/api/resources/servicehealth?view=graph-rest-1.0)
- [serviceHealthIssue](https://learn.microsoft.com/graph/api/resources/servicehealthissue?view=graph-rest-1.0)
