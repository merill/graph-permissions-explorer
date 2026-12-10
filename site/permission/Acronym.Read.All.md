# Acronym.Read.All

> Allows an app to read all acronyms that the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/Acronym.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all acronyms
- Description: Allows an app to read all acronyms without a signed-in user.
- ID: 8c0aed2c-0c61-433d-b63c-6370ddc73248
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all acronyms that the user can access
- Description: Allows an app to read all acronyms that the signed-in user can access.
- ID: 9084c10f-a2d6-4713-8732-348def50fe02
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
