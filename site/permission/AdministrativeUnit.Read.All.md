# AdministrativeUnit.Read.All

> Allows the app to read administrative units and administrative unit membership on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AdministrativeUnit.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all administrative units
- Description: Allows the app to read administrative units and administrative unit membership without a signed-in user.
- ID: 134fd756-38ce-4afd-ba33-e9623dbe66c2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read administrative units
- Description: Allows the app to read administrative units and administrative unit membership on behalf of the signed-in user.
- ID: 3361d15d-be43-4de6-b441-3c746d05163d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (33)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnit |
| GET | `/administrativeUnits/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnit |
| GET | `/administrativeUnits/{id}/members` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitMember |
| GET | `/administrativeUnits/{id}/members/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitMemberByRef |
| POST | `/administrativeUnits/{id}/members/$ref` | beta | Application, Delegated |  |  | New-MgBetaAdministrativeUnitMemberByRef |
| GET | `/administrativeUnits/delta` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdministrativeUnitDelta |
| GET | `/directory/administrativeUnits` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| GET | `/directory/administrativeUnits/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnit, Get-MgBetaDirectoryAdministrativeUnit |
| GET | `/directory/administrativeUnits/{id}/members` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitMember |
| GET | `/directory/administrativeUnits/{id}/members/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDirectoryAdministrativeUnitMemberByRef |
| POST | `/directory/administrativeUnits/{id}/members/$ref` | v1.0 | Application, Delegated |  |  | New-MgDirectoryAdministrativeUnitMemberByRef |
| GET | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItem, Get-MgBetaDirectoryDeletedItem |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsAdministrativeUnit, Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsApplication, Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsGroup, Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsServicePrincipal, Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsUser, Get-MgBetaDirectoryDeletedItemAsUser |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.administrativeUnit')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.application')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.appRoleAssignment')orisof('microsoft.graph.user')` | v1.0 | Delegated | Delegated |  | Get-MgDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.device')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.directoryRole')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.group')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.orgContact')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.servicePrincipal')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.user')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
