# EduRoster.ReadBasic.All

> Allows the app to read a limited subset of properties from both the structure of schools and classes in the organization's roster and education-specific information about all users. Includes name, status, role, email address and photo.

Source: https://graphpermissions.merill.net/permission/EduRoster.ReadBasic.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read a limited subset of the organization's roster
- Description: Allows the app to read a limited subset of properties from both the structure of schools and classes in the organization's roster and education-specific information about all users. Includes name, status, role, email address and photo.
- ID: 0d412a8c-a06c-439f-b3ec-8abcf54d2f96
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/delta` | v1.0, beta | Application | Application |  | Get-MgEducationClassDelta, Get-MgBetaEducationClassDelta |
| GET | `/education/schools/delta` | v1.0, beta | Application | Application |  | Get-MgEducationSchoolDelta, Get-MgBetaEducationSchoolDelta |
| GET | `/education/users/delta` | v1.0, beta | Application | Application |  | Get-MgEducationUserDelta, Get-MgBetaEducationUserDelta |

## Data it exposes

- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
