# EduRoster.Read

> Allows the app to read the structure of schools and classes in an organization's roster and education-specific information about users to be read on behalf of the user.

Source: https://graphpermissions.merill.net/permission/EduRoster.Read.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read users' view of the roster
- Description: Allows the app to read the structure of schools and classes in an organization's roster and education-specific information about users to be read on behalf of the user.
- ID: a4389601-22d9-4096-ac18-36a927199112
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/group` | beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgBetaEducationClassGroup |
| GET | `/education/classes/delta` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationClassDelta, Get-MgBetaEducationClassDelta |
| GET | `/education/me/user` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgEducationMeUser, Get-MgBetaEducationMeUser |
| GET | `/education/schools/{id}/administrativeUnit` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationSchoolAdministrativeUnit, Get-MgBetaEducationSchoolAdministrativeUnit |
| GET | `/education/schools/delta` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationSchoolDelta, Get-MgBetaEducationSchoolDelta |
| GET | `/education/users/{id}/user` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/education/users/delta` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationUserDelta, Get-MgBetaEducationUserDelta |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
