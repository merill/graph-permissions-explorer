# OrgContact.Read.All

> Allows the app to read all organizational contacts on behalf of the signed-in user.  These contacts are managed by the organization and are different from a user's personal contacts.

Source: https://graphpermissions.merill.net/permission/OrgContact.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read organizational contacts
- Description: Allows the app to read all organizational contacts without a signed-in user.  These contacts are managed by the organization and are different from a user's personal contacts.
- ID: e1a88a34-94c4-4418-be12-c87b00e26bea
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organizational contacts
- Description: Allows the app to read all organizational contacts on behalf of the signed-in user.  These contacts are managed by the organization and are different from a user's personal contacts.
- ID: 08432d1b-5911-483c-86df-7980af5cdee0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (20)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/contacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContact, Get-MgBetaContact |
| GET | `/contacts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContact, Get-MgBetaContact |
| GET | `/contacts/{id}/directReports` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactDirectReport, Get-MgBetaContactDirectReport |
| GET | `/contacts/{id}/manager` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactManager, Get-MgBetaContactManager |
| GET | `/contacts/{id}/memberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactMemberOf, Get-MgBetaContactMemberOf |
| POST | `/contacts/{id}/retryServiceProvisioning` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgRetryContactServiceProvisioning, Invoke-MgBetaRetryContactServiceProvisioning |
| GET | `/contacts/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactTransitiveMemberOf, Get-MgBetaContactTransitiveMemberOf |
| GET | `/contacts/{id}/transitiveReports/$count` | beta | Application, Delegated |  |  | Get-MgBetaContactTransitiveReportCount |
| GET | `/contacts/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgContactDelta, Get-MgBetaContactDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.administrativeUnit')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.application')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.appRoleAssignment')orisof('microsoft.graph.user')` | v1.0 | Delegated | Delegated |  | Get-MgDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.device')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.directoryRole')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.group')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.orgContact')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.servicePrincipal')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.user')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated | Delegated | Group-NestingSupport.ReadWrite.All (Application) | Update-MgGroup, Update-MgBetaGroup |
| POST | `/groups/{id}/members/$ref` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupMemberByRef, New-MgBetaGroupMemberByRef |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
