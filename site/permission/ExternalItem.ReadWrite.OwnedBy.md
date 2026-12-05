# ExternalItem.ReadWrite.OwnedBy

> Allows the app to read and write external items on behalf of a signed-in user. The signed-in user must be an administrator. The app can only read external items of the connection that it is authorized to.

Source: https://graphpermissions.merill.net/permission/ExternalItem.ReadWrite.OwnedBy.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write external items
- Description: Allows the app to read and write external items without a signed-in user. The app can only read external items of the connection that it is authorized to.
- ID: 8116ae0f-55c2-452d-9944-d18420f5b2c8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write external items
- Description: Allows the app to read and write external items on behalf of a signed-in user. The signed-in user must be an administrator. The app can only read external items of the connection that it is authorized to.
- ID: 4367b9d7-cee7-4995-853c-a0bdfe95c1f9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/connections/{id}/items/{id}/addactivities` | v1.0, beta | Application |  | ExternalItem.ReadWrite.All (Application) |  |
| POST | `/external/connections/{id}/fullRefresh/groups` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/external/connections/{id}/fullRefresh/groups/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/external/connections/{id}/fullRefresh/items` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/external/connections/{id}/groups` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaExternalConnectionGroup, New-MgExternalConnectionGroup |
| GET | `/external/connections/{id}/groups/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgExternalConnectionGroup |
| PATCH | `/external/connections/{id}/groups/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgExternalConnectionGroup |
| DELETE | `/external/connections/{id}/groups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalConnectionGroup, Remove-MgExternalConnectionGroup |
| POST | `/external/connections/{id}/groups/{id}/members` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgExternalConnectionGroupMember, New-MgBetaExternalConnectionGroupMember |
| DELETE | `/external/connections/{id}/groups/{id}/members/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalConnectionGroupMember, Remove-MgExternalConnectionGroupMember |
| GET | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalConnectionItem, Get-MgExternalConnectionItem |
| PUT | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgExternalConnectionItem, Set-MgBetaExternalConnectionItem |
| PATCH | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalConnectionItem, Remove-MgExternalConnectionItem |
| POST | `external/connections/{id}/items/{id}/addActivities` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [acl](https://learn.microsoft.com/graph/api/resources/externalconnectors-acl?view=graph-rest-1.0)
- [externalActivity](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalactivity?view=graph-rest-1.0)
- [externalActivityResult](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalactivityresult?view=graph-rest-1.0)
- [externalConnection](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalconnection?view=graph-rest-1.0)
- [externalGroup](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalgroup?view=graph-rest-1.0)
- [externalGroupMember](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalgroupmember?view=graph-rest-1.0)
- [externalItem](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalitem?view=graph-rest-1.0)
- [externalItemContent](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalitemcontent?view=graph-rest-1.0)
- [externalItemInformationProtectionLabel](https://learn.microsoft.com/graph/api/resources/externalconnectors-externaliteminformationprotectionlabel?view=graph-rest-1.0)
- [externalconnectors-identity](https://learn.microsoft.com/graph/api/resources/externalconnectors-identity?view=graph-rest-1.0)
- [properties](https://learn.microsoft.com/graph/api/resources/externalconnectors-properties?view=graph-rest-1.0)
- [schema](https://learn.microsoft.com/graph/api/resources/externalconnectors-schema?view=graph-rest-1.0)
