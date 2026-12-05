# EduReports-Reflect.Read.All

> Allows the app to read all tenant users reflect check-ins submissions data without a signed-in user.

Source: https://graphpermissions.merill.net/permission/EduReports-Reflect.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all tenant reflect check-ins submissions data
- Description: Allows the app to read all tenant users reflect check-ins submissions data without a signed-in user.
- ID: c5debf73-bdc8-473d-bf07-f4074ad05f71
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/reports/reflectCheckInResponses` | v1.0, beta | Application |  | EduReports-Reflect.ReadAnonymous.All (Application) | Get-MgEducationReportReflectCheck, Get-MgBetaEducationReportReflectCheck |

## Data it exposes

- [reflectCheckInResponse](https://learn.microsoft.com/graph/api/resources/reflectcheckinresponse?view=graph-rest-1.0)
