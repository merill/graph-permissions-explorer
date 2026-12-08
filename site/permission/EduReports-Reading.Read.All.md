# EduReports-Reading.Read.All

> Allows the app to read all tenant users reading assignments submissions data without a signed-in user.

Source: https://graphpermissions.merill.net/permission/EduReports-Reading.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all tenant reading assignments submissions data
- Description: Allows the app to read all tenant users reading assignments submissions data without a signed-in user.
- ID: ad248c30-1919-40c8-b3d2-304481894e88
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/reports/readingAssignmentSubmissions` | v1.0, beta | Application |  | EduReports-Reading.ReadAnonymous.All (Application) | Get-MgEducationReportReadingAssignmentSubmission, Get-MgBetaEducationReportReadingAssignmentSubmission |
| GET | `/education/reports/readingCoachPassages` | v1.0, beta | Application |  | EduReports-Reading.ReadAnonymous.All (Application) | Get-MgEducationReportReadingCoachPassage, Get-MgBetaEducationReportReadingCoachPassage |
| GET | `/education/reports/speakerAssignmentSubmissions` | v1.0, beta | Application |  | EduReports-Reading.ReadAnonymous.All (Application) | Get-MgEducationReportSpeakerAssignmentSubmission, Get-MgBetaEducationReportSpeakerAssignmentSubmission |

## Data it exposes

- [readingAssignmentSubmission](https://learn.microsoft.com/graph/api/resources/readingassignmentsubmission?view=graph-rest-1.0)
- [readingCoachPassage](https://learn.microsoft.com/graph/api/resources/readingcoachpassage?view=graph-rest-1.0)
- [speakerAssignmentSubmission](https://learn.microsoft.com/graph/api/resources/speakerassignmentsubmission?view=graph-rest-1.0)
