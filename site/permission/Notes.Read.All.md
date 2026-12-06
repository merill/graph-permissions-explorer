# Notes.Read.All

> Allows the app to read OneNote notebooks that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/Notes.Read.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all OneNote notebooks
- Description: Allows the app to read all the OneNote notebooks in your organization, without a signed-in user.
- ID: 3aeca27b-ee3a-4c2b-8ded-80376e2134a4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all OneNote notebooks that user can access
- Description: Allows the app to read OneNote notebooks that the signed-in user has access to in the organization.
- ID: dfabfca6-ee36-4db2-8208-7a28381419b3
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (68)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebook, Get-MgBetaGroupOnenoteNotebook |
| GET | `/groups/{id}/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebook, Get-MgBetaGroupOnenoteNotebook |
| GET | `/groups/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebookSectionGroup, Get-MgBetaGroupOnenoteNotebookSectionGroup |
| GET | `/groups/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebookSection, Get-MgBetaGroupOnenoteNotebookSection |
| POST | `/groups/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebookFromWebUrl, Get-MgBetaGroupOnenoteNotebookFromWebUrl |
| GET | `/groups/{id}/onenote/operations/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteOperation, Get-MgBetaGroupOnenoteOperation |
| GET | `/groups/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgGroupOnenotePage, Get-MgBetaGroupOnenotePage |
| GET | `/groups/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgGroupOnenotePage, Get-MgBetaGroupOnenotePage |
| GET | `/groups/{id}/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgGroupOnenoteResourceContent, Get-MgBetaGroupOnenoteResourceContent |
| GET | `/groups/{id}/onenote/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteSectionGroup, Get-MgBetaGroupOnenoteSectionGroup |
| GET | `/groups/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteSectionGroup, Get-MgBetaGroupOnenoteSectionGroup |
| GET | `/groups/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/groups/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteSectionGroupSection, Get-MgBetaGroupOnenoteSectionGroupSection |
| GET | `/groups/{id}/onenote/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteSection, Get-MgBetaGroupOnenoteSection |
| GET | `/groups/{id}/onenote/sections/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteSection, Get-MgBetaGroupOnenoteSection |
| GET | `/groups/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgGroupOnenoteSectionPage, Get-MgBetaGroupOnenoteSectionPage |
| GET | `/me/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| GET | `/me/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| GET | `/me/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSectionGroup, Get-MgBetaUserOnenoteNotebookSectionGroup |
| GET | `/me/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSection, Get-MgBetaUserOnenoteNotebookSection |
| POST | `/me/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookFromWebUrl, Get-MgBetaUserOnenoteNotebookFromWebUrl |
| GET | `/me/onenote/notebooks/getRecentNotebooks(includePersonalNotebooks={id})` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookRecentNotebook, Get-MgBetaUserOnenoteNotebookRecentNotebook |
| GET | `/me/onenote/operations/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteOperation, Get-MgBetaUserOnenoteOperation |
| GET | `/me/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| GET | `/me/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| GET | `/me/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePageContent, Get-MgBetaUserOnenotePageContent |
| GET | `/me/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenoteResourceContent, Get-MgBetaUserOnenoteResourceContent |
| GET | `/me/onenote/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/me/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/me/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/me/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroupSection, Get-MgBetaUserOnenoteSectionGroupSection |
| GET | `/me/onenote/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/me/onenote/sections/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/me/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenoteSectionPage, Get-MgBetaUserOnenoteSectionPage |
| GET | `/sites/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebook, Get-MgBetaSiteOnenoteNotebook |
| GET | `/sites/{id}/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebook, Get-MgBetaSiteOnenoteNotebook |
| GET | `/sites/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebookSectionGroup, Get-MgBetaSiteOnenoteNotebookSectionGroup |
| GET | `/sites/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebookSection, Get-MgBetaSiteOnenoteNotebookSection |
| POST | `/sites/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebookFromWebUrl, Get-MgBetaSiteOnenoteNotebookFromWebUrl |
| GET | `/sites/{id}/onenote/operations/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteOperation, Get-MgBetaSiteOnenoteOperation |
| GET | `/sites/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgSiteOnenotePage, Get-MgBetaSiteOnenotePage |
| GET | `/sites/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgSiteOnenotePage, Get-MgBetaSiteOnenotePage |
| GET | `/sites/{id}/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgSiteOnenoteResourceContent, Get-MgBetaSiteOnenoteResourceContent |
| GET | `/sites/{id}/onenote/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteSectionGroup, Get-MgBetaSiteOnenoteSectionGroup |
| GET | `/sites/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteSectionGroup, Get-MgBetaSiteOnenoteSectionGroup |
| GET | `/sites/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/sites/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteSectionGroupSection, Get-MgBetaSiteOnenoteSectionGroupSection |
| GET | `/sites/{id}/onenote/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteSection, Get-MgBetaSiteOnenoteSection |
| GET | `/sites/{id}/onenote/sections/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteSection, Get-MgBetaSiteOnenoteSection |
| GET | `/sites/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgSiteOnenoteSectionPage, Get-MgBetaSiteOnenoteSectionPage |
| GET | `/users/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| GET | `/users/{id}/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| GET | `/users/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSectionGroup, Get-MgBetaUserOnenoteNotebookSectionGroup |
| GET | `/users/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSection, Get-MgBetaUserOnenoteNotebookSection |
| POST | `/users/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookFromWebUrl, Get-MgBetaUserOnenoteNotebookFromWebUrl |
| GET | `/users/{id}/onenote/notebooks/getRecentNotebooks(includePersonalNotebooks={id})` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookRecentNotebook, Get-MgBetaUserOnenoteNotebookRecentNotebook |
| GET | `/users/{id}/onenote/operations/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteOperation, Get-MgBetaUserOnenoteOperation |
| GET | `/users/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| GET | `/users/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| GET | `/users/{id}/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePageContent, Get-MgBetaUserOnenotePageContent |
| GET | `/users/{id}/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenoteResourceContent, Get-MgBetaUserOnenoteResourceContent |
| GET | `/users/{id}/onenote/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/users/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/users/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/users/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroupSection, Get-MgBetaUserOnenoteSectionGroupSection |
| GET | `/users/{id}/onenote/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/users/{id}/onenote/sections/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/users/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenoteSectionPage, Get-MgBetaUserOnenoteSectionPage |

## Data it exposes

- [notebook](https://learn.microsoft.com/graph/api/resources/notebook?view=graph-rest-1.0)
- [onenoteOperation](https://learn.microsoft.com/graph/api/resources/onenoteoperation?view=graph-rest-1.0)
- [onenotePage](https://learn.microsoft.com/graph/api/resources/onenotepage?view=graph-rest-1.0)
- [onenoteResource](https://learn.microsoft.com/graph/api/resources/onenoteresource?view=graph-rest-1.0)
- [onenoteSection](https://learn.microsoft.com/graph/api/resources/onenotesection?view=graph-rest-1.0)
- [onenotePage](https://learn.microsoft.com/graph/api/resources/page?view=graph-rest-1.0)
- [recentNotebook](https://learn.microsoft.com/graph/api/resources/recentnotebook?view=graph-rest-1.0)
- [oneNoteResource](https://learn.microsoft.com/graph/api/resources/resource?view=graph-rest-1.0)
- [sectionGroup](https://learn.microsoft.com/graph/api/resources/sectiongroup?view=graph-rest-1.0)
