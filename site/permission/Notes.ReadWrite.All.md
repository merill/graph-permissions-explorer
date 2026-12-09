# Notes.ReadWrite.All

> Allows the app to read, share, and modify OneNote notebooks that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/Notes.ReadWrite.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all OneNote notebooks
- Description: Allows the app to read all the OneNote notebooks in your organization, without a signed-in user.
- ID: 0c458cef-11f3-48c2-a568-c66751c238c0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all OneNote notebooks that user can access
- Description: Allows the app to read, share, and modify OneNote notebooks that the signed-in user has access to in the organization.
- ID: 64ac0503-b4fa-45d9-b544-71a463f05da0
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (123)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/reassign` | v1.0, beta | Application |  | EduAssignments.ReadWrite.All (Application) | Invoke-MgReassignEducationClassAssignmentSubmission, Invoke-MgBetaReassignEducationClassAssignmentSubmission |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/submit` | v1.0, beta | Application |  | EduAssignments.ReadWrite.All (Application) | Submit-MgEducationClassAssignmentSubmission, Submit-MgBetaEducationClassAssignmentSubmission |
| POST | `/education/classes/{id}/assignments/{id}/submissions/{id}/unsubmit` | v1.0, beta | Application |  | EduAssignments.ReadWrite.All (Application) | Invoke-MgUnsubmitEducationClassAssignmentSubmission, Invoke-MgBetaUnsubmitEducationClassAssignmentSubmission |
| GET | `/groups/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebook, Get-MgBetaGroupOnenoteNotebook |
| POST | `/groups/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgGroupOnenoteNotebook, New-MgBetaGroupOnenoteNotebook |
| GET | `/groups/{id}/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgGroupOnenoteNotebook, Get-MgBetaGroupOnenoteNotebook |
| POST | `/groups/{id}/onenote/notebooks/{id}/copyNotebook` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgGroupOnenoteNotebook, Copy-MgBetaGroupOnenoteNotebook |
| GET | `/groups/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebookSectionGroup, Get-MgBetaGroupOnenoteNotebookSectionGroup |
| POST | `/groups/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgGroupOnenoteNotebookSectionGroup, New-MgBetaGroupOnenoteNotebookSectionGroup |
| GET | `/groups/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteNotebookSection, Get-MgBetaGroupOnenoteNotebookSection |
| POST | `/groups/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgGroupOnenoteNotebookSection, New-MgBetaGroupOnenoteNotebookSection |
| POST | `/groups/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgGroupOnenoteNotebookFromWebUrl, Get-MgBetaGroupOnenoteNotebookFromWebUrl |
| GET | `/groups/{id}/onenote/operations/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgGroupOnenoteOperation, Get-MgBetaGroupOnenoteOperation |
| GET | `/groups/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgGroupOnenotePage, Get-MgBetaGroupOnenotePage |
| POST | `/groups/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgGroupOnenotePage, New-MgBetaGroupOnenotePage |
| GET | `/groups/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgGroupOnenotePage, Get-MgBetaGroupOnenotePage |
| DELETE | `/groups/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) | Remove-MgGroupOnenotePage, Remove-MgBetaGroupOnenotePage |
| PATCH | `/groups/{id}/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/onenote/pages/{id}/copyToSection` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgGroupOnenotePageToSection, Copy-MgBetaGroupOnenotePageToSection |
| GET | `/groups/{id}/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Read (Delegated) | Get-MgGroupOnenoteResourceContent, Get-MgBetaGroupOnenoteResourceContent |
| GET | `/groups/{id}/onenote/sectionGroups` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgGroupOnenoteSectionGroup, Get-MgBetaGroupOnenoteSectionGroup |
| GET | `/groups/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgGroupOnenoteSectionGroup, Get-MgBetaGroupOnenoteSectionGroup |
| GET | `/groups/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| POST | `/groups/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/groups/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgGroupOnenoteSectionGroupSection, Get-MgBetaGroupOnenoteSectionGroupSection |
| POST | `/groups/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgGroupOnenoteSectionGroupSection, New-MgBetaGroupOnenoteSectionGroupSection |
| GET | `/groups/{id}/onenote/sections` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgGroupOnenoteSection, Get-MgBetaGroupOnenoteSection |
| GET | `/groups/{id}/onenote/sections/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgGroupOnenoteSection, Get-MgBetaGroupOnenoteSection |
| POST | `/groups/{id}/onenote/sections/{id}/copyToNotebook` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgGroupOnenoteSectionToNotebook, Copy-MgBetaGroupOnenoteSectionToNotebook |
| POST | `/groups/{id}/onenote/sections/{id}/copyToSectionGroup` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgGroupOnenoteSectionToSectionGroup, Copy-MgBetaGroupOnenoteSectionToSectionGroup |
| GET | `/groups/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgGroupOnenoteSectionPage, Get-MgBetaGroupOnenoteSectionPage |
| POST | `/groups/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgGroupOnenoteSectionPage, New-MgBetaGroupOnenoteSectionPage |
| GET | `/me/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/me/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteNotebook, New-MgBetaUserOnenoteNotebook |
| GET | `/me/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/me/onenote/notebooks/{id}/copyNotebook` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenoteNotebook, Copy-MgBetaUserOnenoteNotebook |
| GET | `/me/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSectionGroup, Get-MgBetaUserOnenoteNotebookSectionGroup |
| POST | `/me/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteNotebookSectionGroup, New-MgBetaUserOnenoteNotebookSectionGroup |
| GET | `/me/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSection, Get-MgBetaUserOnenoteNotebookSection |
| POST | `/me/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteNotebookSection, New-MgBetaUserOnenoteNotebookSection |
| POST | `/me/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteNotebookFromWebUrl, Get-MgBetaUserOnenoteNotebookFromWebUrl |
| GET | `/me/onenote/notebooks/getRecentNotebooks(includePersonalNotebooks={id})` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteNotebookRecentNotebook, Get-MgBetaUserOnenoteNotebookRecentNotebook |
| GET | `/me/onenote/operations/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteOperation, Get-MgBetaUserOnenoteOperation |
| GET | `/me/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| POST | `/me/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenotePage, New-MgBetaUserOnenotePage |
| GET | `/me/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| DELETE | `/me/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) | Remove-MgUserOnenotePage, Remove-MgBetaUserOnenotePage |
| GET | `/me/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePageContent, Get-MgBetaUserOnenotePageContent |
| PATCH | `/me/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) |  |
| POST | `/me/onenote/pages/{id}/copyToSection` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenotePageToSection, Copy-MgBetaUserOnenotePageToSection |
| GET | `/me/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Read (Delegated) | Get-MgUserOnenoteResourceContent, Get-MgBetaUserOnenoteResourceContent |
| GET | `/me/onenote/sectionGroups` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/me/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/me/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| POST | `/me/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/me/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroupSection, Get-MgBetaUserOnenoteSectionGroupSection |
| POST | `/me/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteSectionGroupSection, New-MgBetaUserOnenoteSectionGroupSection |
| GET | `/me/onenote/sections` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/me/onenote/sections/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| POST | `/me/onenote/sections/{id}/copyToNotebook` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenoteSectionToNotebook, Copy-MgBetaUserOnenoteSectionToNotebook |
| POST | `/me/onenote/sections/{id}/copyToSectionGroup` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenoteSectionToSectionGroup, Copy-MgBetaUserOnenoteSectionToSectionGroup |
| GET | `/me/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenoteSectionPage, Get-MgBetaUserOnenoteSectionPage |
| POST | `/me/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteSectionPage, New-MgBetaUserOnenoteSectionPage |
| GET | `/sites/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebook, Get-MgBetaSiteOnenoteNotebook |
| POST | `/sites/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgSiteOnenoteNotebook, New-MgBetaSiteOnenoteNotebook |
| GET | `/sites/{id}/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgSiteOnenoteNotebook, Get-MgBetaSiteOnenoteNotebook |
| POST | `/sites/{id}/onenote/notebooks/{id}/copyNotebook` | beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgBetaSiteOnenoteNotebook |
| GET | `/sites/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebookSectionGroup, Get-MgBetaSiteOnenoteNotebookSectionGroup |
| POST | `/sites/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgSiteOnenoteNotebookSectionGroup, New-MgBetaSiteOnenoteNotebookSectionGroup |
| GET | `/sites/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteNotebookSection, Get-MgBetaSiteOnenoteNotebookSection |
| POST | `/sites/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgSiteOnenoteNotebookSection, New-MgBetaSiteOnenoteNotebookSection |
| POST | `/sites/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgSiteOnenoteNotebookFromWebUrl, Get-MgBetaSiteOnenoteNotebookFromWebUrl |
| GET | `/sites/{id}/onenote/operations/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgSiteOnenoteOperation, Get-MgBetaSiteOnenoteOperation |
| GET | `/sites/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgSiteOnenotePage, Get-MgBetaSiteOnenotePage |
| POST | `/sites/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgSiteOnenotePage, New-MgBetaSiteOnenotePage |
| GET | `/sites/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgSiteOnenotePage, Get-MgBetaSiteOnenotePage |
| DELETE | `/sites/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) | Remove-MgSiteOnenotePage, Remove-MgBetaSiteOnenotePage |
| PATCH | `/sites/{id}/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/onenote/pages/{id}/copyToSection` | beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgBetaSiteOnenotePageToSection |
| GET | `/sites/{id}/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Read (Delegated) | Get-MgSiteOnenoteResourceContent, Get-MgBetaSiteOnenoteResourceContent |
| GET | `/sites/{id}/onenote/sectionGroups` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgSiteOnenoteSectionGroup, Get-MgBetaSiteOnenoteSectionGroup |
| GET | `/sites/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgSiteOnenoteSectionGroup, Get-MgBetaSiteOnenoteSectionGroup |
| GET | `/sites/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| POST | `/sites/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/sites/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgSiteOnenoteSectionGroupSection, Get-MgBetaSiteOnenoteSectionGroupSection |
| POST | `/sites/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgSiteOnenoteSectionGroupSection, New-MgBetaSiteOnenoteSectionGroupSection |
| GET | `/sites/{id}/onenote/sections` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgSiteOnenoteSection, Get-MgBetaSiteOnenoteSection |
| GET | `/sites/{id}/onenote/sections/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgSiteOnenoteSection, Get-MgBetaSiteOnenoteSection |
| POST | `/sites/{id}/onenote/sections/{id}/copyToNotebook` | beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgBetaSiteOnenoteSectionToNotebook |
| POST | `/sites/{id}/onenote/sections/{id}/copyToSectionGroup` | beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgBetaSiteOnenoteSectionToSectionGroup |
| GET | `/sites/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgSiteOnenoteSectionPage, Get-MgBetaSiteOnenoteSectionPage |
| POST | `/sites/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgSiteOnenoteSectionPage, New-MgBetaSiteOnenoteSectionPage |
| GET | `/users/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/users/{id}/onenote/notebooks` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteNotebook, New-MgBetaUserOnenoteNotebook |
| GET | `/users/{id}/onenote/notebooks/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteNotebook, Get-MgBetaUserOnenoteNotebook |
| POST | `/users/{id}/onenote/notebooks/{id}/copyNotebook` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenoteNotebook, Copy-MgBetaUserOnenoteNotebook |
| GET | `/users/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSectionGroup, Get-MgBetaUserOnenoteNotebookSectionGroup |
| POST | `/users/{id}/onenote/notebooks/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteNotebookSectionGroup, New-MgBetaUserOnenoteNotebookSectionGroup |
| GET | `/users/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteNotebookSection, Get-MgBetaUserOnenoteNotebookSection |
| POST | `/users/{id}/onenote/notebooks/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteNotebookSection, New-MgBetaUserOnenoteNotebookSection |
| POST | `/users/{id}/onenote/notebooks/GetNotebookFromWebUrl` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteNotebookFromWebUrl, Get-MgBetaUserOnenoteNotebookFromWebUrl |
| GET | `/users/{id}/onenote/notebooks/getRecentNotebooks(includePersonalNotebooks={id})` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteNotebookRecentNotebook, Get-MgBetaUserOnenoteNotebookRecentNotebook |
| GET | `/users/{id}/onenote/operations/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteOperation, Get-MgBetaUserOnenoteOperation |
| GET | `/users/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| POST | `/users/{id}/onenote/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenotePage, New-MgBetaUserOnenotePage |
| GET | `/users/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePage, Get-MgBetaUserOnenotePage |
| DELETE | `/users/{id}/onenote/pages/{id}` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) | Remove-MgUserOnenotePage, Remove-MgBetaUserOnenotePage |
| GET | `/users/{id}/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenotePageContent, Get-MgBetaUserOnenotePageContent |
| PATCH | `/users/{id}/onenote/pages/{id}/content` | v1.0, beta | Application, Delegated | Application | Notes.ReadWrite (Delegated) |  |
| POST | `/users/{id}/onenote/pages/{id}/copyToSection` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenotePageToSection, Copy-MgBetaUserOnenotePageToSection |
| GET | `/users/{id}/onenote/resources/{id}/content` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Read (Delegated) | Get-MgUserOnenoteResourceContent, Get-MgBetaUserOnenoteResourceContent |
| GET | `/users/{id}/onenote/sectionGroups` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/users/{id}/onenote/sectionGroups/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroup, Get-MgBetaUserOnenoteSectionGroup |
| GET | `/users/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| POST | `/users/{id}/onenote/sectionGroups/{id}/sectionGroups` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) |  |
| GET | `/users/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Get-MgUserOnenoteSectionGroupSection, Get-MgBetaUserOnenoteSectionGroupSection |
| POST | `/users/{id}/onenote/sectionGroups/{id}/sections` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteSectionGroupSection, New-MgBetaUserOnenoteSectionGroupSection |
| GET | `/users/{id}/onenote/sections` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| GET | `/users/{id}/onenote/sections/{id}` | v1.0, beta | Application, Delegated |  | Notes.Read.All (Application), Notes.Create (Delegated) | Get-MgUserOnenoteSection, Get-MgBetaUserOnenoteSection |
| POST | `/users/{id}/onenote/sections/{id}/copyToNotebook` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenoteSectionToNotebook, Copy-MgBetaUserOnenoteSectionToNotebook |
| POST | `/users/{id}/onenote/sections/{id}/copyToSectionGroup` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | Copy-MgUserOnenoteSectionToSectionGroup, Copy-MgBetaUserOnenoteSectionToSectionGroup |
| GET | `/users/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Read (Delegated) | Get-MgUserOnenoteSectionPage, Get-MgBetaUserOnenoteSectionPage |
| POST | `/users/{id}/onenote/sections/{id}/pages` | v1.0, beta | Application, Delegated | Application | Notes.Create (Delegated) | New-MgUserOnenoteSectionPage, New-MgBetaUserOnenoteSectionPage |

## Data it exposes

- [educationSubmission](https://learn.microsoft.com/graph/api/resources/educationsubmission?view=graph-rest-1.0)
- [notebook](https://learn.microsoft.com/graph/api/resources/notebook?view=graph-rest-1.0)
- [onenoteOperation](https://learn.microsoft.com/graph/api/resources/onenoteoperation?view=graph-rest-1.0)
- [onenotePage](https://learn.microsoft.com/graph/api/resources/onenotepage?view=graph-rest-1.0)
- [onenoteResource](https://learn.microsoft.com/graph/api/resources/onenoteresource?view=graph-rest-1.0)
- [onenoteSection](https://learn.microsoft.com/graph/api/resources/onenotesection?view=graph-rest-1.0)
- [onenotePage](https://learn.microsoft.com/graph/api/resources/page?view=graph-rest-1.0)
- [patchContentCommand](https://learn.microsoft.com/graph/api/resources/patchcontentcommand?view=graph-rest-1.0)
- [recentNotebook](https://learn.microsoft.com/graph/api/resources/recentnotebook?view=graph-rest-1.0)
- [oneNoteResource](https://learn.microsoft.com/graph/api/resources/resource?view=graph-rest-1.0)
- [sectionGroup](https://learn.microsoft.com/graph/api/resources/sectiongroup?view=graph-rest-1.0)
