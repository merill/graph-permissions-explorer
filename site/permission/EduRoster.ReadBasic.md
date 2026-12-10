# EduRoster.ReadBasic

> Allows the app to read a limited subset of the properties from the structure of schools and classes in an organization's roster and a limited subset of properties about users to be read on behalf of the user. Includes name, status, education role, email address and photo.

Source: https://graphpermissions.merill.net/permission/EduRoster.ReadBasic.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read a limited subset of users' view of the roster
- Description: Allows the app to read a limited subset of the properties from the structure of schools and classes in an organization's roster and a limited subset of properties about users to be read on behalf of the user. Includes name, status, education role, email address and photo.
- ID: 5d186531-d1bf-4f07-8cea-7c42119e1bd9
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (24)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClass, Get-MgBetaEducationClass |
| GET | `/education/classes/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClass, Get-MgBetaEducationClass |
| GET | `/education/classes/{id}/group` | beta | Delegated | Delegated |  | Get-MgBetaEducationClassGroup |
| GET | `/education/classes/{id}/members` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassMember, Get-MgBetaEducationClassMember |
| GET | `/education/classes/{id}/schools` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassSchool, Get-MgBetaEducationClassSchool |
| GET | `/education/classes/{id}/teachers` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassTeacher, Get-MgBetaEducationClassTeacher |
| GET | `/education/classes/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationClassDelta, Get-MgBetaEducationClassDelta |
| GET | `/education/me` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMe, Get-MgBetaEducationMe |
| GET | `/education/me/classes` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMeClass, Get-MgBetaEducationMeClass |
| GET | `/education/me/schools` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMeSchool, Get-MgBetaEducationMeSchool |
| GET | `/education/me/taughtClasses` | v1.0 | Delegated | Delegated |  | Get-MgEducationMeTaughtClass |
| GET | `/education/me/user` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationMeUser, Get-MgBetaEducationMeUser |
| GET | `/education/schools` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationSchool, Get-MgBetaEducationSchool |
| GET | `/education/schools/{id}` | v1.0 | Delegated | Delegated |  | Get-MgEducationSchool |
| GET | `/education/schools/{id}/administrativeUnit` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationSchoolAdministrativeUnit, Get-MgBetaEducationSchoolAdministrativeUnit |
| GET | `/education/schools/{id}/classes` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationSchoolClass, Get-MgBetaEducationSchoolClass |
| GET | `/education/schools/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationSchoolDelta, Get-MgBetaEducationSchoolDelta |
| GET | `/education/users/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationUser, Get-MgBetaEducationUser |
| GET | `/education/users/{id}/classes` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationUserClass, Get-MgBetaEducationUserClass |
| GET | `/education/users/{id}/schools` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationUserSchool, Get-MgBetaEducationUserSchool |
| GET | `/education/users/{id}/taughtClasses` | v1.0 | Delegated | Delegated |  | Get-MgEducationUserTaughtClass |
| GET | `/education/users/{id}/user` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/education/users/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgEducationUserDelta, Get-MgBetaEducationUserDelta |
| GET | `/education/users/schools` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
