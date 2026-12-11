# EduRoster.ReadWrite

> Allows the app to read and write the structure of schools and classes in an organization's roster and education-specific information about users to be read and written on behalf of the user.

Source: https://graphpermissions.merill.net/permission/EduRoster.ReadWrite.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and write users' view of the roster
- Description: Allows the app to read and write the structure of schools and classes in an organization's roster and education-specific information about users to be read and written on behalf of the user.
- ID: 359e19a6-e3fa-4d7f-bcab-d28ec592b51e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/delta` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationClassDelta, Get-MgBetaEducationClassDelta |
| GET | `/education/schools/delta` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationSchoolDelta, Get-MgBetaEducationSchoolDelta |
| GET | `/education/users/delta` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationUserDelta, Get-MgBetaEducationUserDelta |

## Data it exposes

- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
