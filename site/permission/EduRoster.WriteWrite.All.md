# EduRoster.WriteWrite.All

> 

Source: https://graphpermissions.merill.net/permission/EduRoster.WriteWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/schools/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationSchoolDelta, Get-MgBetaEducationSchoolDelta |
| GET | `/education/users/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationUserDelta, Get-MgBetaEducationUserDelta |

## Data it exposes

- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
