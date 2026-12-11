# ExternalItem.Read.All

> Allow the app to read external datasets and content, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ExternalItem.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all external items
- Description: Allows the app to read all external items without a signed-in user.
- ID: 7a7cffad-37d2-4f48-afa4-c6ab129adcc2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read items in external datasets
- Description: Allow the app to read external datasets and content, on behalf of the signed-in user.
- ID: 922f9392-b1b7-483c-a4be-0089be7704fb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/copilot/retrieval` | v1.0, beta | Delegated |  | Files.Read.All (Delegated) |  |
| GET | `/external/connections/{id}/groups/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgExternalConnectionGroup |
| GET | `/external/connections/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | ExternalItem.ReadWrite.OwnedBy (Application) | Get-MgBetaExternalConnectionItem, Get-MgExternalConnectionItem |
| POST | `/search/grounding` | beta | Delegated |  | Files.Read.All (Delegated) |  |
| POST | `/search/query` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Invoke-MgQuerySearch, Invoke-MgBetaQuerySearch |

## Data it exposes

- [externalConnection](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalconnection?view=graph-rest-1.0)
- [externalGroup](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalgroup?view=graph-rest-1.0)
- [externalItem](https://learn.microsoft.com/graph/api/resources/externalconnectors-externalitem?view=graph-rest-1.0)
- [search-api-overview](https://learn.microsoft.com/graph/api/resources/search-api-overview?view=graph-rest-1.0)
- [searchHit](https://learn.microsoft.com/graph/api/resources/searchhit?view=graph-rest-1.0)
- [searchRequest](https://learn.microsoft.com/graph/api/resources/searchrequest?view=graph-rest-1.0)
- [searchResponse](https://learn.microsoft.com/graph/api/resources/searchresponse?view=graph-rest-1.0)
