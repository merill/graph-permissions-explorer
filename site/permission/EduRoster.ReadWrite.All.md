# EduRoster.ReadWrite.All

> Allows the app to read and write the structure of schools and classes in the organization's roster and education-specific information about all users to be read and written.

Source: https://graphpermissions.merill.net/permission/EduRoster.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write the organization's roster
- Description: Allows the app to read and write the structure of schools and classes in the organization's roster and education-specific information about all users to be read and written.
- ID: d1808e82-ce13-47af-ae0d-f9b254e6d58a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)


## APIs (52)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes` | v1.0, beta | Application | Application |  | Get-MgEducationClass, Get-MgBetaEducationClass |
| POST | `/education/classes` | v1.0, beta | Application | Application |  | New-MgEducationClass, New-MgBetaEducationClass |
| GET | `/education/classes/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationClass, Get-MgBetaEducationClass |
| PATCH | `/education/classes/{id}` | v1.0, beta | Application | Application |  | Update-MgEducationClass, Update-MgBetaEducationClass |
| DELETE | `/education/classes/{id}` | v1.0, beta | Application | Application |  | Remove-MgEducationClass, Remove-MgBetaEducationClass |
| GET | `/education/classes/{id}/group` | beta | Application |  | Directory.Read.All (Application) | Get-MgBetaEducationClassGroup |
| GET | `/education/classes/{id}/members` | v1.0, beta | Application | Application |  | Get-MgEducationClassMember, Get-MgBetaEducationClassMember |
| POST | `/education/classes/{id}/members` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/classes/{id}/members/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/classes/{id}/members/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgEducationClassMemberEducationUserByRef, Remove-MgBetaEducationClassMemberEducationUserByRef |
| POST | `/education/classes/{id}/members/$ref` | v1.0, beta | Application | Application |  | New-MgEducationClassMemberByRef, New-MgBetaEducationClassMemberByRef |
| GET | `/education/classes/{id}/schools` | v1.0, beta | Application |  | EduRoster.Read.All (Application) | Get-MgEducationClassSchool, Get-MgBetaEducationClassSchool |
| GET | `/education/classes/{id}/teachers` | v1.0, beta | Application | Application |  | Get-MgEducationClassTeacher, Get-MgBetaEducationClassTeacher |
| POST | `/education/classes/{id}/teachers` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/classes/{id}/teachers/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/classes/{id}/teachers/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgEducationClassTeacherEducationUserByRef, Remove-MgBetaEducationClassTeacherEducationUserByRef |
| POST | `/education/classes/{id}/teachers/$ref` | v1.0, beta | Application | Application |  | New-MgEducationClassTeacherByRef, New-MgBetaEducationClassTeacherByRef |
| GET | `/education/classes/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationClassDelta, Get-MgBetaEducationClassDelta |
| GET | `/education/me` | v1.0, beta | Application | Application |  | Get-MgEducationMe, Get-MgBetaEducationMe |
| PATCH | `/education/me` | v1.0, beta | Application | Application |  | Update-MgEducationMe, Update-MgBetaEducationMe |
| GET | `/education/me/classes` | v1.0, beta | Application |  | EduRoster.Read.All (Application) | Get-MgEducationMeClass, Get-MgBetaEducationMeClass |
| GET | `/education/me/schools` | v1.0, beta | Application |  | EduRoster.Read.All (Application) | Get-MgEducationMeSchool, Get-MgBetaEducationMeSchool |
| GET | `/education/me/taughtClasses` | v1.0 | Application |  | EduRoster.Read.All (Application) | Get-MgEducationMeTaughtClass |
| GET | `/education/me/user` | v1.0, beta | Application |  | Directory.Read.All (Application) | Get-MgEducationMeUser, Get-MgBetaEducationMeUser |
| GET | `/education/schools` | v1.0, beta | Application | Application |  | Get-MgEducationSchool, Get-MgBetaEducationSchool |
| POST | `/education/schools` | v1.0, beta | Application | Application |  | New-MgEducationSchool, New-MgBetaEducationSchool |
| GET | `/education/schools/{id}` | v1.0 | Application | Application |  | Get-MgEducationSchool |
| PATCH | `/education/schools/{id}` | v1.0, beta | Application | Application |  | Update-MgEducationSchool, Update-MgBetaEducationSchool |
| DELETE | `/education/schools/{id}` | v1.0, beta | Application | Application |  | Remove-MgEducationSchool, Remove-MgBetaEducationSchool |
| GET | `/education/schools/{id}/administrativeUnit` | v1.0, beta | Application |  | Directory.Read.All (Application) | Get-MgEducationSchoolAdministrativeUnit, Get-MgBetaEducationSchoolAdministrativeUnit |
| GET | `/education/schools/{id}/classes` | v1.0, beta | Application | Application |  | Get-MgEducationSchoolClass, Get-MgBetaEducationSchoolClass |
| POST | `/education/schools/{id}/classes` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/schools/{id}/classes/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/schools/{id}/classes/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgEducationSchoolClassEducationClassByRef, Remove-MgBetaEducationSchoolClassEducationClassByRef |
| POST | `/education/schools/{id}/classes/$ref` | v1.0, beta | Application | Application |  | New-MgEducationSchoolClassByRef, New-MgBetaEducationSchoolClassByRef |
| GET | `/education/schools/{id}/users` | v1.0, beta | Application | Application |  | Get-MgEducationSchoolUser, Get-MgBetaEducationSchoolUser |
| POST | `/education/schools/{id}/users` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/schools/{id}/users/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/education/schools/{id}/users/{id}/$ref` | v1.0, beta | Application | Application |  | Remove-MgEducationSchoolUserEducationUserByRef, Remove-MgBetaEducationSchoolUserEducationUserByRef |
| POST | `/education/schools/{id}/users/$ref` | v1.0, beta | Application | Application |  | New-MgEducationSchoolUserByRef, New-MgBetaEducationSchoolUserByRef |
| GET | `/education/schools/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationSchoolDelta, Get-MgBetaEducationSchoolDelta |
| GET | `/education/users` | v1.0, beta | Application | Application |  | Get-MgEducationUser, Get-MgBetaEducationUser |
| POST | `/education/users` | v1.0, beta | Application | Application |  | New-MgEducationUser, New-MgBetaEducationUser |
| GET | `/education/users/{id}` | v1.0, beta | Application | Application |  | Get-MgEducationUser, Get-MgBetaEducationUser |
| PATCH | `/education/users/{id}` | v1.0, beta | Application | Application |  | Update-MgEducationUser, Update-MgBetaEducationUser |
| DELETE | `/education/users/{id}` | v1.0, beta | Application | Application |  | Remove-MgEducationUser, Remove-MgBetaEducationUser |
| GET | `/education/users/{id}/classes` | v1.0, beta | Application |  | EduRoster.Read.All (Application) | Get-MgEducationUserClass, Get-MgBetaEducationUserClass |
| GET | `/education/users/{id}/schools` | v1.0, beta | Application |  | EduRoster.Read.All (Application) | Get-MgEducationUserSchool, Get-MgBetaEducationUserSchool |
| GET | `/education/users/{id}/taughtClasses` | v1.0 | Application |  | EduRoster.Read.All (Application) | Get-MgEducationUserTaughtClass |
| GET | `/education/users/{id}/user` | v1.0, beta | Application |  | Directory.Read.All (Application) |  |
| GET | `/education/users/delta` | v1.0, beta | Application |  | EduRoster.ReadBasic.All (Application) | Get-MgEducationUserDelta, Get-MgBetaEducationUserDelta |
| GET | `/education/users/schools` | beta | Application |  | EduRoster.Read.All (Application) |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [assignedPlan](https://learn.microsoft.com/graph/api/resources/assignedplan?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationOnPremisesInfo](https://learn.microsoft.com/graph/api/resources/educationonpremisesinfo?view=graph-rest-1.0)
- [educationOrganization](https://learn.microsoft.com/graph/api/resources/educationorganization?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [educationStudent](https://learn.microsoft.com/graph/api/resources/educationstudent?view=graph-rest-1.0)
- [Teacher](https://learn.microsoft.com/graph/api/resources/educationteacher?view=graph-rest-1.0)
- [educationTerm](https://learn.microsoft.com/graph/api/resources/educationterm?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/identityset?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [physicalAddress](https://learn.microsoft.com/graph/api/resources/physicaladdress?view=graph-rest-1.0)
- [provisionedPlan](https://learn.microsoft.com/graph/api/resources/provisionedplan?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
