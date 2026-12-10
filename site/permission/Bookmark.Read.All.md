# Bookmark.Read.All

> Allows an app to read all bookmarks that the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/Bookmark.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all bookmarks
- Description: Allows an app to read all bookmarks without a signed-in user.
- ID: be95e614-8ef3-49eb-8464-1c9503433b86
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all bookmarks that the user can access
- Description: Allows an app to read all bookmarks that the signed-in user can access.
- ID: 98b17b35-f3b1-4849-a85f-9f13733002f0
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/search/query` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Invoke-MgQuerySearch, Invoke-MgBetaQuerySearch |

## Data it exposes

- [search-api-overview](https://learn.microsoft.com/graph/api/resources/search-api-overview?view=graph-rest-1.0)
- [searchHit](https://learn.microsoft.com/graph/api/resources/searchhit?view=graph-rest-1.0)
- [searchRequest](https://learn.microsoft.com/graph/api/resources/searchrequest?view=graph-rest-1.0)
- [searchResponse](https://learn.microsoft.com/graph/api/resources/searchresponse?view=graph-rest-1.0)
