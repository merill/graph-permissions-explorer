# Group.Create

> Allows the app to create groups without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Group.Create.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Create groups
- Description: Allows the app to create groups without a signed-in user.
- ID: bf7b1a76-6e77-406b-b258-bf5c7720e98f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/administrativeUnits/{id}/members/$ref` | beta | Application |  |  | New-MgBetaAdministrativeUnitMemberByRef |
| POST | `/directory/administrativeunits/{id}/members` | v1.0, beta | Application |  |  | New-MgDirectoryAdministrativeUnitMember, New-MgBetaDirectoryAdministrativeUnitMember |
| POST | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application |  |  | New-MgDirectoryAdministrativeUnitMemberByRef |
| POST | `/groups` | v1.0, beta | Application | Application |  | New-MgGroup, New-MgBetaGroup |

## Data it exposes

- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
