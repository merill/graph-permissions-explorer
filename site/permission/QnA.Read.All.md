# QnA.Read.All

> Allows an app to read all question and answer sets that the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/QnA.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all Question and Answers 
- Description: Allows an app to read all question and answers, without a signed-in user.
- ID: ee49e170-1dd1-4030-b44c-61ad6e98f743
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all Questions and Answers that the user can access.
- Description: Allows an app to read all question and answer sets that the signed-in user can access.
- ID: f73fa04f-b9a5-4df9-8843-993ce928925e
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
