# TermStore.ReadWrite.All

> Allows the app to read or modify data that the signed-in user has access to. This includes all sets, groups and terms in the term store.

Source: https://graphpermissions.merill.net/permission/TermStore.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all term store data
- Description: Allows the app to read, edit or write all term store data, without a signed-in user. This includes all sets, groups and terms in the term store.
- ID: f12eb8d6-28e3-46e6-b2c0-b7e4dc69fc95
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write term store data
- Description: Allows the app to read or modify data that the signed-in user has access to. This includes all sets, groups and terms in the term store.
- ID: 6c37c71d-f50f-4bff-8fd3-8a41da390140
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (47)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/sites/{id}/termstore` | v1.0, beta | Delegated | Delegated |  | Update-MgSiteTermStore, Update-MgBetaSiteTermStore |
| GET | `/sites/{id}/termStore` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStore, Get-MgBetaSiteTermStore |
| GET | `/sites/{id}/termStore/groups` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreGroup |
| POST | `/sites/{id}/termStore/groups` | v1.0 | Delegated | Delegated |  | New-MgSiteTermStoreGroup |
| GET | `/sites/{id}/termStore/groups/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreGroup, Get-MgBetaSiteTermStoreGroup |
| DELETE | `/sites/{id}/termStore/groups/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgSiteTermStoreGroup |
| GET | `/sites/{id}/termstore/groups/{id}/sets` | v1.0, beta | Delegated |  | TermStore.Read.All (Delegated) | Get-MgSiteTermStoreGroupSet, Get-MgBetaSiteTermStoreGroupSet |
| GET | `/sites/{id}/termStore/groups/{id}/sets/{id}/terms/{id}` | v1.0, beta | Delegated |  | TermStore.Read.All (Delegated) | Get-MgSiteTermStoreGroupSetTerm, Get-MgBetaSiteTermStoreGroupSetTerm |
| POST | `/sites/{id}/termStore/sets` | v1.0 | Delegated | Delegated |  | New-MgSiteTermStoreSet |
| DELETE | `/sites/{id}/termstore/sets/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgSiteTermStoreSet, Remove-MgBetaSiteTermStoreSet |
| GET | `/sites/{id}/termStore/sets/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreSet, Get-MgBetaSiteTermStoreSet |
| PATCH | `/sites/{id}/termStore/sets/{id}` | v1.0 | Delegated | Delegated |  | Update-MgSiteTermStoreSet |
| GET | `/sites/{id}/termStore/sets/{id}/children` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreSetChild |
| POST | `/sites/{id}/termStore/sets/{id}/children` | v1.0 | Delegated | Delegated |  | New-MgSiteTermStoreSetChild |
| GET | `/sites/{id}/termStore/sets/{id}/relations` | v1.0 | Delegated |  | TermStore.Read.All (Delegated) | Get-MgSiteTermStoreSetRelation |
| GET | `/sites/{id}/termStore/sets/{id}/terms/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreSetTerm, Get-MgBetaSiteTermStoreSetTerm |
| PATCH | `/sites/{id}/termStore/sets/{id}/terms/{id}` | v1.0 | Delegated | Delegated |  | Update-MgSiteTermStoreSetTerm |
| DELETE | `/sites/{id}/termStore/sets/{id}/terms/{id}` | v1.0 | Delegated | Delegated |  | Remove-MgSiteTermStoreSetTerm |
| GET | `/sites/{id}/termStore/sets/{id}/terms/{id}/children` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreSetTermChild |
| POST | `/sites/{id}/termStore/sets/{id}/terms/{id}/children` | v1.0 | Delegated | Delegated |  | New-MgSiteTermStoreSetTermChild |
| GET | `/sites/{id}/termStore/sets/{id}/terms/{id}/relations` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreSetTermRelation |
| POST | `/sites/{id}/termStore/sets/{id}/terms/{id}/relations` | v1.0 | Delegated | Delegated |  | New-MgSiteTermStoreSetTermRelation |
| GET | `/termStore` | beta | Delegated | Delegated |  |  |
| PATCH | `/termStore` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/groups` | beta | Delegated | Delegated |  |  |
| POST | `/termStore/groups` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/groups/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/termStore/groups/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/groups/{id}/sets` | beta | Delegated |  | TermStore.Read.All (Delegated) |  |
| GET | `/termStore/groups/{id}/sets/{id}/terms/{id}` | beta | Delegated |  | TermStore.Read.All (Delegated) |  |
| POST | `/termStore/sets` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/termStore/sets/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/termStore/sets/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/children` | beta | Delegated | Delegated |  |  |
| POST | `/termStore/sets/{id}/children` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/relations` | beta | Delegated |  | TermStore.Read.All (Delegated) |  |
| GET | `/termStore/sets/{id}/terms/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/termStore/sets/{id}/terms/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/termStore/sets/{id}/terms/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/terms/{id}/children` | beta | Delegated | Delegated |  |  |
| POST | `/termStore/sets/{id}/terms/{id}/children` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/terms/{id}/relations` | beta | Delegated | Delegated |  |  |
| POST | `/termStore/sets/{id}/terms/{id}/relations` | beta | Delegated | Delegated |  |  |
| PATCH | `sites/{id}/termStore` | v1.0 | Delegated | Delegated |  |  |
| GET | `sites/{id}/termStore/groups/{id}/sets` | v1.0 | Delegated |  | TermStore.Read.All (Delegated) |  |
| DELETE | `sites/{id}/termStore/sets/{id}` | v1.0 | Delegated | Delegated |  |  |

## Data it exposes

- [keyValue](https://learn.microsoft.com/graph/api/resources/keyvalue?view=graph-rest-1.0)
- [Group](https://learn.microsoft.com/graph/api/resources/termstore-group?view=graph-rest-1.0)
- [localizedDescription](https://learn.microsoft.com/graph/api/resources/termstore-localizeddescription?view=graph-rest-1.0)
- [localizedLabel](https://learn.microsoft.com/graph/api/resources/termstore-localizedlabel?view=graph-rest-1.0)
- [localizedName](https://learn.microsoft.com/graph/api/resources/termstore-localizedname?view=graph-rest-1.0)
- [relation](https://learn.microsoft.com/graph/api/resources/termstore-relation?view=graph-rest-1.0)
- [set](https://learn.microsoft.com/graph/api/resources/termstore-set?view=graph-rest-1.0)
- [store](https://learn.microsoft.com/graph/api/resources/termstore-store?view=graph-rest-1.0)
- [term](https://learn.microsoft.com/graph/api/resources/termstore-term?view=graph-rest-1.0)
