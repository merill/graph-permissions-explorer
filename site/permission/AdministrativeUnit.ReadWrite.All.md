# AdministrativeUnit.ReadWrite.All

> Allows the app to create, read, update, and delete administrative units and manage administrative unit membership on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AdministrativeUnit.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all administrative units
- Description: Allows the app to create, read, update, and delete administrative units and manage administrative unit membership without a signed-in user.
- ID: 5eb59dd3-1da2-4329-8733-9dabdc435916
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write administrative units
- Description: Allows the app to create, read, update, and delete administrative units and manage administrative unit membership on behalf of the signed-in user.
- ID: 7b8a2d34-6b3f-4542-a343-54651608ad81
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnit |
| POST | `/administrativeUnits` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaAdministrativeUnit |
| GET | `/administrativeUnits/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnit |
| PATCH | `/administrativeUnits/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaAdministrativeUnit |
| DELETE | `/administrativeUnits/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaAdministrativeUnit |
| POST | `/administrativeunits/{id}/members` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaAdministrativeUnitMember |
| GET | `/administrativeUnits/{id}/members` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitMember |
| DELETE | `/administrativeunits/{id}/members/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/administrativeUnits/{id}/members/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/administrativeUnits/{id}/members/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaAdministrativeUnitMemberDirectoryObjectByRef |
| GET | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgBetaAdministrativeUnitMemberByRef |
| POST | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated |  |  | New-MgBetaAdministrativeUnitMemberByRef |
| GET | `/administrativeUnits/delta` | beta | Application, Delegated |  | AdministrativeUnit.Read.All (Application) | Get-MgBetaAdministrativeUnitDelta |
| GET | `/directory/administrativeUnits` | v1.0, beta | Application, Delegated | Delegated | AdministrativeUnit.Read.All (Application) | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| POST | `/directory/administrativeUnits` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryAdministrativeUnit, New-MgBetaDirectoryAdministrativeUnit |
| GET | `/directory/administrativeUnits/{id}` | v1.0, beta | Application, Delegated | Delegated | AdministrativeUnit.Read.All (Application) | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| PATCH | `/directory/administrativeUnits/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryAdministrativeUnit, Update-MgBetaDirectoryAdministrativeUnit |
| DELETE | `/directory/administrativeUnits/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgDirectoryAdministrativeUnit |
| POST | `/directory/administrativeunits/{id}/members` | v1.0, beta | Application, Delegated | Delegated |  | New-MgDirectoryAdministrativeUnitMember, New-MgBetaDirectoryAdministrativeUnitMember |
| GET | `/directory/administrativeUnits/{id}/members` | v1.0 | Application, Delegated | Delegated | Member.Read.Hidden (Application) | Get-MgDirectoryAdministrativeUnitMember |
| DELETE | `/directory/administrativeunits/{id}/members/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/administrativeUnits/{id}/members/{id}` | v1.0 | Application, Delegated | Delegated | AdministrativeUnit.Read.All (Application) |  |
| DELETE | `/directory/administrativeUnits/{id}/members/{id}/$ref` | v1.0 | Application, Delegated | Application, Delegated |  | Remove-MgDirectoryAdministrativeUnitMemberDirectoryObjectByRef |
| GET | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated |  | Member.Read.Hidden (Application) | Get-MgDirectoryAdministrativeUnitMemberByRef |
| POST | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated |  |  | New-MgDirectoryAdministrativeUnitMemberByRef |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application, Delegated | Delegated |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
