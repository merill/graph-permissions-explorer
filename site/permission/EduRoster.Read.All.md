# EduRoster.Read.All

> Allows the app to read the structure of schools and classes in the organization's roster and education-specific information about all users to be read.

Source: https://graphpermissions.merill.net/permission/EduRoster.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read the organization's roster
- Description: Allows the app to read the structure of schools and classes in the organization's roster and education-specific information about all users to be read.
- ID: e0ac9e1b-cb65-4fc5-87c5-1a8bc181f648
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes` | v1.0, beta | Application | Application |  | Get-MgEducationClass, Get-MgBetaEducationClass |
| GET | `/education/classes/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationClass, Get-MgBetaEducationClass |
| GET | `/education/classes/{id}/group` | beta | Application | Application |  | Get-MgBetaEducationClassGroup |
| GET | `/education/classes/{id}/members` | v1.0, beta | Application | Application |  | Get-MgEducationClassMember, Get-MgBetaEducationClassMember |
| GET | `/education/classes/{id}/schools` | v1.0, beta | Application | Application |  | Get-MgEducationClassSchool, Get-MgBetaEducationClassSchool |
| GET | `/education/classes/{id}/teachers` | v1.0, beta | Application | Application |  | Get-MgEducationClassTeacher, Get-MgBetaEducationClassTeacher |
| GET | `/education/classes/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationClassDelta, Get-MgBetaEducationClassDelta |
| GET | `/education/me` | v1.0, beta | Application | Application |  | Get-MgEducationMe, Get-MgBetaEducationMe |
| GET | `/education/me/classes` | v1.0, beta | Application | Application |  | Get-MgEducationMeClass, Get-MgBetaEducationMeClass |
| GET | `/education/me/schools` | v1.0, beta | Application | Application |  | Get-MgEducationMeSchool, Get-MgBetaEducationMeSchool |
| GET | `/education/me/taughtClasses` | v1.0 | Application | Application |  | Get-MgEducationMeTaughtClass |
| GET | `/education/me/user` | v1.0, beta | Application | Application |  | Get-MgEducationMeUser, Get-MgBetaEducationMeUser |
| GET | `/education/schools` | v1.0, beta | Application | Application |  | Get-MgEducationSchool, Get-MgBetaEducationSchool |
| GET | `/education/schools/{id}` | v1.0 | Application | Application |  | Get-MgEducationSchool |
| GET | `/education/schools/{id}/administrativeUnit` | v1.0, beta | Application | Application |  | Get-MgEducationSchoolAdministrativeUnit, Get-MgBetaEducationSchoolAdministrativeUnit |
| GET | `/education/schools/{id}/classes` | v1.0, beta | Application | Application |  | Get-MgEducationSchoolClass, Get-MgBetaEducationSchoolClass |
| GET | `/education/schools/{id}/users` | v1.0, beta | Application | Application |  | Get-MgEducationSchoolUser, Get-MgBetaEducationSchoolUser |
| GET | `/education/schools/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationSchoolDelta, Get-MgBetaEducationSchoolDelta |
| GET | `/education/users` | v1.0, beta | Application | Application |  | Get-MgEducationUser, Get-MgBetaEducationUser |
| GET | `/education/users/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationUser, Get-MgBetaEducationUser |
| GET | `/education/users/{id}/classes` | v1.0, beta | Application | Application |  | Get-MgEducationUserClass, Get-MgBetaEducationUserClass |
| GET | `/education/users/{id}/schools` | v1.0, beta | Application | Application |  | Get-MgEducationUserSchool, Get-MgBetaEducationUserSchool |
| GET | `/education/users/{id}/taughtClasses` | v1.0 | Application | Application |  | Get-MgEducationUserTaughtClass |
| GET | `/education/users/{id}/user` | v1.0, beta | Application | Application |  |  |
| GET | `/education/users/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationUserDelta, Get-MgBetaEducationUserDelta |
| GET | `/education/users/schools` | beta | Application | Application |  |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
