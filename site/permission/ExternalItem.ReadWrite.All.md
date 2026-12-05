# ExternalItem.ReadWrite.All

> Allows the app to read and write all external items on behalf of a signed-in user. The signed-in user must be an administrator.

Source: https://graphpermissions.merill.net/permission/ExternalItem.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write items in external datasets
- Description: Allow the app to read or write items in all external datasets that the app is authorized to access
- ID: 38c3d6ee-69ee-422f-b954-e17819665354
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all external items
- Description: Allows the app to read and write all external items on behalf of a signed-in user. The signed-in user must be an administrator.
- ID: b02c54f8-eb48-4c50-a9f0-a149e5a2012f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/connections/{id}/items/{id}/addactivities` | v1.0, beta | Application | Application |  |  |
| POST | `/external/connections/{id}/fullRefresh/groups` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) |  |
| POST | `/external/connections/{id}/fullRefresh/groups/{id}/members` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) |  |
| POST | `/external/connections/{id}/fullRefresh/items` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) |  |
| POST | `/external/connections/{id}/groups` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | New-MgBetaExternalConnectionGroup, New-MgExternalConnectionGroup |
| GET | `/external/connections/{id}/groups/{id}` | v1.0 | Application, Delegated |  | ExternalItem.Read.All (Application) | Get-MgExternalConnectionGroup |
| PATCH | `/external/connections/{id}/groups/{id}` | v1.0 | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | Update-MgExternalConnectionGroup |
| DELETE | `/external/connections/{id}/groups/{id}` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | Remove-MgBetaExternalConnectionGroup, Remove-MgExternalConnectionGroup |
| POST | `/external/connections/{id}/groups/{id}/members` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | New-MgExternalConnectionGroupMember, New-MgBetaExternalConnectionGroupMember |
| DELETE | `/external/connections/{id}/groups/{id}/members/{id}` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | Remove-MgBetaExternalConnectionGroupMember, Remove-MgExternalConnectionGroupMember |
| GET | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | Get-MgBetaExternalConnectionItem, Get-MgExternalConnectionItem |
| PUT | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | Set-MgExternalConnectionItem, Set-MgBetaExternalConnectionItem |
| PATCH | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) |  |
| DELETE | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | Remove-MgBetaExternalConnectionItem, Remove-MgExternalConnectionItem |
| POST | `external/connections/{id}/items/{id}/addActivities` | v1.0, beta | Application |  | ExternalItem.ReadWrite.OwnedBy (Application) |  |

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
