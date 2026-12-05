# Member.Read.Hidden

> Allows the app to read the memberships of hidden groups and administrative units on behalf of the signed-in user, for those hidden groups and administrative units that the signed-in user has access to.

Source: https://graphpermissions.merill.net/permission/Member.Read.Hidden.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all hidden memberships
- Description: Allows the app to read the memberships of hidden groups and administrative units without a signed-in user.
- ID: 658aa5d8-239f-45c4-aa12-864f4fc7e490
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read hidden memberships
- Description: Allows the app to read the memberships of hidden groups and administrative units on behalf of the signed-in user, for those hidden groups and administrative units that the signed-in user has access to.
- ID: f6a3db3e-f7e8-4ed2-a414-557c8c9830be
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/members` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitMember |
| GET | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitMemberByRef |
| GET | `/directory/administrativeUnits/{id}/members` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitMember |
| GET | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitMemberByRef |
| GET | `/education/classes/{id}/members` | v1.0, beta | Application |  | EduRoster.Read.All (Application) | Get-MgEducationClassMember, Get-MgBetaEducationClassMember |
| POST | `/education/classes/{id}/members` | v1.0, beta | Application |  |  |  |
| POST | `/education/classes/{id}/members/$ref` | v1.0, beta | Application |  |  | New-MgEducationClassMemberByRef, New-MgBetaEducationClassMemberByRef |
| GET | `/groups/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupMember, Get-MgBetaGroupMember |
| GET | `/groups/{id}/transitiveMembers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupTransitiveMember, Get-MgBetaGroupTransitiveMember |

## Data it exposes

- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [educationClass](https://learn.microsoft.com/graph/api/resources/educationclass?view=graph-rest-1.0)
- [educationUser](https://learn.microsoft.com/graph/api/resources/educationuser?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
