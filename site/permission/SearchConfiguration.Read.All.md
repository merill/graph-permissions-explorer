# SearchConfiguration.Read.All

> Allows the app to read search configuration, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SearchConfiguration.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read your organization's search configuration
- Description: Allows the app to read search configurations, without a signed-in user.
- ID: ada977a5-b8b1-493b-9a91-66c206d76ecf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's search configuration
- Description: Allows the app to read search configuration, on behalf of the signed-in user.
- ID: 7d307522-aa38-4cd0-bd60-90c6f0ac50bd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/search/acronyms` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSearchAcronym, Get-MgBetaSearchAcronym |
| POST | `/search/acronyms` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSearchAcronym, New-MgBetaSearchAcronym |
| GET | `/search/acronyms/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSearchAcronym, Get-MgBetaSearchAcronym |
| PATCH | `/search/acronyms/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSearchAcronym, Update-MgBetaSearchAcronym |
| DELETE | `/search/acronyms/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSearchAcronym, Remove-MgBetaSearchAcronym |
| GET | `/search/bookmarks` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSearchBookmark, Get-MgBetaSearchBookmark |
| POST | `/search/bookmarks` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSearchBookmark, New-MgBetaSearchBookmark |
| GET | `/search/bookmarks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSearchBookmark, Get-MgBetaSearchBookmark |
| PATCH | `/search/bookmarks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSearchBookmark, Update-MgBetaSearchBookmark |
| DELETE | `/search/bookmarks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSearchBookmark, Remove-MgBetaSearchBookmark |
| PATCH | `/search/qna/{id}` | beta | Application, Delegated |  | SearchConfiguration.ReadWrite.All (Application) |  |
| GET | `/search/qnas` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSearchQna, Get-MgBetaSearchQna |
| POST | `/search/qnas` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSearchQna, New-MgBetaSearchQna |
| GET | `/search/qnas/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSearchQna, Get-MgBetaSearchQna |
| PATCH | `/search/qnas/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSearchQna, Update-MgBetaSearchQna |
| DELETE | `/search/qnas/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSearchQna, Remove-MgBetaSearchQna |

## Data it exposes

- [acronym](https://learn.microsoft.com/graph/api/resources/search-acronym?view=graph-rest-1.0)
- [answerKeyword](https://learn.microsoft.com/graph/api/resources/search-answerkeyword?view=graph-rest-1.0)
- [answerVariant](https://learn.microsoft.com/graph/api/resources/search-answervariant?view=graph-rest-1.0)
- [search-api-answers-overview](https://learn.microsoft.com/graph/api/resources/search-api-answers-overview?view=graph-rest-1.0)
- [bookmark](https://learn.microsoft.com/graph/api/resources/search-bookmark?view=graph-rest-1.0)
- [qna](https://learn.microsoft.com/graph/api/resources/search-qna?view=graph-rest-1.0)
- [searchAnswer](https://learn.microsoft.com/graph/api/resources/search-searchanswer?view=graph-rest-1.0)
