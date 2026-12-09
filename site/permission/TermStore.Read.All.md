# TermStore.Read.All

> Allows the app to read the term store data that the signed-in user has access to. This includes all sets, groups and terms in the term store.

Source: https://graphpermissions.merill.net/permission/TermStore.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all term store data
- Description: Allows the app to read all term store data, without a signed-in user. This includes all sets, groups and terms in the term store.
- ID: ea047cc2-df29-4f3e-83a3-205de61501ca
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read term store data
- Description: Allows the app to read the term store data that the signed-in user has access to. This includes all sets, groups and terms in the term store.
- ID: 297f747b-0005-475b-8fef-c890f5152b38
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/sites/{id}/termStore` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStore, Get-MgBetaSiteTermStore |
| GET | `/sites/{id}/termStore/groups` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreGroup |
| GET | `/sites/{id}/termStore/groups/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreGroup, Get-MgBetaSiteTermStoreGroup |
| GET | `/sites/{id}/termstore/groups/{id}/sets` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreGroupSet, Get-MgBetaSiteTermStoreGroupSet |
| GET | `/sites/{id}/termStore/groups/{id}/sets/{id}/terms/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreGroupSetTerm, Get-MgBetaSiteTermStoreGroupSetTerm |
| GET | `/sites/{id}/termStore/sets/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreSet, Get-MgBetaSiteTermStoreSet |
| GET | `/sites/{id}/termStore/sets/{id}/children` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreSetChild |
| GET | `/sites/{id}/termStore/sets/{id}/relations` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreSetRelation |
| GET | `/sites/{id}/termStore/sets/{id}/terms/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteTermStoreSetTerm, Get-MgBetaSiteTermStoreSetTerm |
| GET | `/sites/{id}/termStore/sets/{id}/terms/{id}/children` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreSetTermChild |
| GET | `/sites/{id}/termStore/sets/{id}/terms/{id}/relations` | v1.0 | Delegated | Delegated |  | Get-MgSiteTermStoreSetTermRelation |
| GET | `/termStore` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/groups` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/groups/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/groups/{id}/sets` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/groups/{id}/sets/{id}/terms/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/children` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/relations` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/terms/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/terms/{id}/children` | beta | Delegated | Delegated |  |  |
| GET | `/termStore/sets/{id}/terms/{id}/relations` | beta | Delegated | Delegated |  |  |
| GET | `sites/{id}/termStore/groups/{id}/sets` | v1.0 | Delegated | Delegated |  |  |

## Data it exposes

- [Group](https://learn.microsoft.com/graph/api/resources/termstore-group?view=graph-rest-1.0)
- [relation](https://learn.microsoft.com/graph/api/resources/termstore-relation?view=graph-rest-1.0)
- [set](https://learn.microsoft.com/graph/api/resources/termstore-set?view=graph-rest-1.0)
- [store](https://learn.microsoft.com/graph/api/resources/termstore-store?view=graph-rest-1.0)
- [term](https://learn.microsoft.com/graph/api/resources/termstore-term?view=graph-rest-1.0)
