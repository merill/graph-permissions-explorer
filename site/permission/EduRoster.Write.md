# EduRoster.Write

> 

Source: https://graphpermissions.merill.net/permission/EduRoster.Write.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/education/classes/{id}/group` | beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgBetaEducationClassGroup |
| GET | `/education/me/user` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgEducationMeUser, Get-MgBetaEducationMeUser |
| GET | `/education/schools/{id}/administrativeUnit` | v1.0, beta | Delegated |  | EduRoster.ReadBasic (Delegated) | Get-MgEducationSchoolAdministrativeUnit, Get-MgBetaEducationSchoolAdministrativeUnit |
| GET | `/education/users/{id}/user` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [educationSchool](https://learn.microsoft.com/graph/api/resources/educationschool?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
