# Notes.Create

> Allows the app to read the titles of OneNote notebooks and sections and to create new pages, notebooks, and sections on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Notes.Create.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Create user OneNote notebooks
- Description: Allows the app to read the titles of OneNote notebooks and sections and to create new pages, notebooks, and sections on behalf of the signed-in user.
- ID: 9d822255-d64d-4b7a-afdb-833b9a97ed02
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (94)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteNotebook, Get-MgBetaGroupOnenoteNotebook |
| POST | `/groups/{id}/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | New-MgGroupOnenoteNotebook, New-MgBetaGroupOnenoteNotebook |
| GET | `/groups/{id}/onenote/notebooks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteNotebook, Get-MgBetaGroupOnenoteNotebook |
| POST | `/groups/{id}/onenote/notebooks/{id}/copyNotebook` | v1.0, beta | Delegated | Delegated |  | Copy-MgGroupOnenoteNotebook, Copy-MgBetaGroupOnenoteNotebook |
| GET | `/groups/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteNotebookSectionGroup, Get-MgBetaGroupOnenoteNotebookSectionGroup |
| POST | `/groups/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | New-MgGroupOnenoteNotebookSectionGroup, New-MgBetaGroupOnenoteNotebookSectionGroup |
| GET | `/groups/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteNotebookSection, Get-MgBetaGroupOnenoteNotebookSection |
| POST | `/groups/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgGroupOnenoteNotebookSection, New-MgBetaGroupOnenoteNotebookSection |
| POST | `/groups/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteNotebookFromWebUrl, Get-MgBetaGroupOnenoteNotebookFromWebUrl |
| GET | `/groups/{id}/onenote/operations/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteOperation, Get-MgBetaGroupOnenoteOperation |
| POST | `/groups/{id}/onenote/pages` | v1.0, beta | Delegated | Delegated |  | New-MgGroupOnenotePage, New-MgBetaGroupOnenotePage |
| POST | `/groups/{id}/onenote/pages/{id}/copyToSection` | v1.0, beta | Delegated | Delegated |  | Copy-MgGroupOnenotePageToSection, Copy-MgBetaGroupOnenotePageToSection |
| GET | `/groups/{id}/onenote/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteSectionGroup, Get-MgBetaGroupOnenoteSectionGroup |
| GET | `/groups/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteSectionGroup, Get-MgBetaGroupOnenoteSectionGroup |
| GET | `/groups/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteSectionGroupSection, Get-MgBetaGroupOnenoteSectionGroupSection |
| POST | `/groups/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgGroupOnenoteSectionGroupSection, New-MgBetaGroupOnenoteSectionGroupSection |
| GET | `/groups/{id}/onenote/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteSection, Get-MgBetaGroupOnenoteSection |
| GET | `/groups/{id}/onenote/sections/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupOnenoteSection, Get-MgBetaGroupOnenoteSection |
| POST | `/groups/{id}/onenote/sections/{id}/copyToNotebook` | v1.0, beta | Delegated | Delegated |  | Copy-MgGroupOnenoteSectionToNotebook, Copy-MgBetaGroupOnenoteSectionToNotebook |
| POST | `/groups/{id}/onenote/sections/{id}/copyToSectionGroup` | v1.0, beta | Delegated | Delegated |  | Copy-MgGroupOnenoteSectionToSectionGroup, Copy-MgBetaGroupOnenoteSectionToSectionGroup |
| POST | `/groups/{id}/onenote/sections/{id}/pages` | v1.0, beta | Delegated | Delegated |  | New-MgGroupOnenoteSectionPage, New-MgBetaGroupOnenoteSectionPage |
| GET | `/me/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/me/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteNotebook, New-MgBetaUserOnenoteNotebook |
| GET | `/me/onenote/notebooks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/me/onenote/notebooks/{id}/copyNotebook` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenoteNotebook, Copy-MgBetaUserOnenoteNotebook |
| GET | `/me/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookSectionGroup, Get-MgBetaUserOnenoteNotebookSectionGroup |
| POST | `/me/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteNotebookSectionGroup, New-MgBetaUserOnenoteNotebookSectionGroup |
| GET | `/me/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookSection, Get-MgBetaUserOnenoteNotebookSection |
| POST | `/me/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteNotebookSection, New-MgBetaUserOnenoteNotebookSection |
| POST | `/me/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookFromWebUrl, Get-MgBetaUserOnenoteNotebookFromWebUrl |
| GET | `/me/onenote/notebooks/getRecentNotebooks(includePersonalNotebooks={id})` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookRecentNotebook, Get-MgBetaUserOnenoteNotebookRecentNotebook |
| GET | `/me/onenote/operations/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteOperation, Get-MgBetaUserOnenoteOperation |
| POST | `/me/onenote/pages` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenotePage, New-MgBetaUserOnenotePage |
| POST | `/me/onenote/pages/{id}/copyToSection` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenotePageToSection, Copy-MgBetaUserOnenotePageToSection |
| GET | `/me/onenote/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/me/onenote/sectionGroups/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/me/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSectionGroupSection, Get-MgBetaUserOnenoteSectionGroupSection |
| POST | `/me/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteSectionGroupSection, New-MgBetaUserOnenoteSectionGroupSection |
| GET | `/me/onenote/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/me/onenote/sections/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| POST | `/me/onenote/sections/{id}/copyToNotebook` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenoteSectionToNotebook, Copy-MgBetaUserOnenoteSectionToNotebook |
| POST | `/me/onenote/sections/{id}/copyToSectionGroup` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenoteSectionToSectionGroup, Copy-MgBetaUserOnenoteSectionToSectionGroup |
| POST | `/me/onenote/sections/{id}/pages` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteSectionPage, New-MgBetaUserOnenoteSectionPage |
| GET | `/sites/{id}/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteNotebook, Get-MgBetaSiteOnenoteNotebook |
| POST | `/sites/{id}/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | New-MgSiteOnenoteNotebook, New-MgBetaSiteOnenoteNotebook |
| GET | `/sites/{id}/onenote/notebooks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteNotebook, Get-MgBetaSiteOnenoteNotebook |
| POST | `/sites/{id}/onenote/notebooks/{id}/copyNotebook` | beta | Delegated | Delegated |  | Copy-MgBetaSiteOnenoteNotebook |
| GET | `/sites/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteNotebookSectionGroup, Get-MgBetaSiteOnenoteNotebookSectionGroup |
| POST | `/sites/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | New-MgSiteOnenoteNotebookSectionGroup, New-MgBetaSiteOnenoteNotebookSectionGroup |
| GET | `/sites/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteNotebookSection, Get-MgBetaSiteOnenoteNotebookSection |
| POST | `/sites/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgSiteOnenoteNotebookSection, New-MgBetaSiteOnenoteNotebookSection |
| POST | `/sites/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteNotebookFromWebUrl, Get-MgBetaSiteOnenoteNotebookFromWebUrl |
| GET | `/sites/{id}/onenote/operations/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteOperation, Get-MgBetaSiteOnenoteOperation |
| POST | `/sites/{id}/onenote/pages` | v1.0, beta | Delegated | Delegated |  | New-MgSiteOnenotePage, New-MgBetaSiteOnenotePage |
| POST | `/sites/{id}/onenote/pages/{id}/copyToSection` | beta | Delegated | Delegated |  | Copy-MgBetaSiteOnenotePageToSection |
| GET | `/sites/{id}/onenote/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteSectionGroup, Get-MgBetaSiteOnenoteSectionGroup |
| GET | `/sites/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteSectionGroup, Get-MgBetaSiteOnenoteSectionGroup |
| GET | `/sites/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteSectionGroupSection, Get-MgBetaSiteOnenoteSectionGroupSection |
| POST | `/sites/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgSiteOnenoteSectionGroupSection, New-MgBetaSiteOnenoteSectionGroupSection |
| GET | `/sites/{id}/onenote/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteSection, Get-MgBetaSiteOnenoteSection |
| GET | `/sites/{id}/onenote/sections/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteOnenoteSection, Get-MgBetaSiteOnenoteSection |
| POST | `/sites/{id}/onenote/sections/{id}/copyToNotebook` | beta | Delegated | Delegated |  | Copy-MgBetaSiteOnenoteSectionToNotebook |
| POST | `/sites/{id}/onenote/sections/{id}/copyToSectionGroup` | beta | Delegated | Delegated |  | Copy-MgBetaSiteOnenoteSectionToSectionGroup |
| POST | `/sites/{id}/onenote/sections/{id}/pages` | v1.0, beta | Delegated | Delegated |  | New-MgSiteOnenoteSectionPage, New-MgBetaSiteOnenoteSectionPage |
| GET | `/users/{id}/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/users/{id}/onenote/notebooks` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteNotebook, New-MgBetaUserOnenoteNotebook |
| GET | `/users/{id}/onenote/notebooks/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/users/{id}/onenote/notebooks/{id}/copyNotebook` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenoteNotebook, Copy-MgBetaUserOnenoteNotebook |
| GET | `/users/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookSectionGroup, Get-MgBetaUserOnenoteNotebookSectionGroup |
| POST | `/users/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteNotebookSectionGroup, New-MgBetaUserOnenoteNotebookSectionGroup |
| GET | `/users/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookSection, Get-MgBetaUserOnenoteNotebookSection |
| POST | `/users/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteNotebookSection, New-MgBetaUserOnenoteNotebookSection |
| POST | `/users/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookFromWebUrl, Get-MgBetaUserOnenoteNotebookFromWebUrl |
| GET | `/users/{id}/onenote/notebooks/getRecentNotebooks(includePersonalNotebooks={id})` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteNotebookRecentNotebook, Get-MgBetaUserOnenoteNotebookRecentNotebook |
| GET | `/users/{id}/onenote/operations/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteOperation, Get-MgBetaUserOnenoteOperation |
| POST | `/users/{id}/onenote/pages` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenotePage, New-MgBetaUserOnenotePage |
| POST | `/users/{id}/onenote/pages/{id}/copyToSection` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenotePageToSection, Copy-MgBetaUserOnenotePageToSection |
| GET | `/users/{id}/onenote/sectionGroups` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/users/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/users/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSectionGroupSection, Get-MgBetaUserOnenoteSectionGroupSection |
| POST | `/users/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteSectionGroupSection, New-MgBetaUserOnenoteSectionGroupSection |
| GET | `/users/{id}/onenote/sections` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/users/{id}/onenote/sections/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| POST | `/users/{id}/onenote/sections/{id}/copyToNotebook` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenoteSectionToNotebook, Copy-MgBetaUserOnenoteSectionToNotebook |
| POST | `/users/{id}/onenote/sections/{id}/copyToSectionGroup` | v1.0, beta | Delegated | Delegated |  | Copy-MgUserOnenoteSectionToSectionGroup, Copy-MgBetaUserOnenoteSectionToSectionGroup |
| POST | `/users/{id}/onenote/sections/{id}/pages` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnenoteSectionPage, New-MgBetaUserOnenoteSectionPage |

## Data it exposes

- [notebook](https://learn.microsoft.com/graph/api/resources/notebook?view=graph-rest-1.0)
- [onenoteOperation](https://learn.microsoft.com/graph/api/resources/onenoteoperation?view=graph-rest-1.0)
- [onenotePage](https://learn.microsoft.com/graph/api/resources/onenotepage?view=graph-rest-1.0)
- [onenoteSection](https://learn.microsoft.com/graph/api/resources/onenotesection?view=graph-rest-1.0)
- [onenotePage](https://learn.microsoft.com/graph/api/resources/page?view=graph-rest-1.0)
- [recentNotebook](https://learn.microsoft.com/graph/api/resources/recentnotebook?view=graph-rest-1.0)
- [sectionGroup](https://learn.microsoft.com/graph/api/resources/sectiongroup?view=graph-rest-1.0)
