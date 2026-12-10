# BrowserSiteLists.ReadWrite.All

> Allows an app to read and write the browser site lists configured for your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/BrowserSiteLists.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all browser site lists for your organization
- Description: Allows an app to read and write all browser site lists configured for your organization, without a signed-in user.
- ID: 8349ca94-3061-44d5-9bfb-33774ea5e4f9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write browser site lists for your organization
- Description: Allows an app to read and write the browser site lists configured for your organization, on behalf of the signed-in user.
- ID: 83b34c85-95bf-497b-a04e-b58eca9d49d0
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/edge/internetExplorerMode/siteLists` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteList, Get-MgBetaAdminEdgeInternetExplorerModeSiteList |
| POST | `/admin/edge/internetExplorerMode/siteLists` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgAdminEdgeInternetExplorerModeSiteList, New-MgBetaAdminEdgeInternetExplorerModeSiteList |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteList, Get-MgBetaAdminEdgeInternetExplorerModeSiteList |
| PATCH | `/admin/edge/internetExplorerMode/siteLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminEdgeInternetExplorerModeSiteList, Update-MgBetaAdminEdgeInternetExplorerModeSiteList |
| DELETE | `/admin/edge/internetExplorerMode/siteLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminEdgeInternetExplorerModeSiteList, Remove-MgBetaAdminEdgeInternetExplorerModeSiteList |
| POST | `/admin/edge/internetExplorerMode/siteLists/{id}/publish` | v1.0, beta | Application, Delegated | Application, Delegated |  | Publish-MgAdminEdgeInternetExplorerModeSiteList, Publish-MgBetaAdminEdgeInternetExplorerModeSiteList |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sharedCookies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSharedCookie, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSharedCookie |
| POST | `/admin/edge/internetExplorerMode/siteLists/{id}/sharedCookies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgAdminEdgeInternetExplorerModeSiteListSharedCookie, New-MgBetaAdminEdgeInternetExplorerModeSiteListSharedCookie |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sharedCookies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSharedCookie, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSharedCookie |
| PATCH | `/admin/edge/internetExplorerMode/siteLists/{id}/sharedCookies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminEdgeInternetExplorerModeSiteListSharedCookie, Update-MgBetaAdminEdgeInternetExplorerModeSiteListSharedCookie |
| DELETE | `/admin/edge/internetExplorerMode/siteLists/{id}/sharedCookies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminEdgeInternetExplorerModeSiteListSharedCookie, Remove-MgBetaAdminEdgeInternetExplorerModeSiteListSharedCookie |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sites` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSite, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSite |
| POST | `/admin/edge/internetExplorerMode/siteLists/{id}/sites` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgAdminEdgeInternetExplorerModeSiteListSite, New-MgBetaAdminEdgeInternetExplorerModeSiteListSite |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sites/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSite, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSite |
| PATCH | `/admin/edge/internetExplorerMode/siteLists/{id}/sites/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminEdgeInternetExplorerModeSiteListSite, Update-MgBetaAdminEdgeInternetExplorerModeSiteListSite |
| DELETE | `/admin/edge/internetExplorerMode/siteLists/{id}/sites/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminEdgeInternetExplorerModeSiteListSite, Remove-MgBetaAdminEdgeInternetExplorerModeSiteListSite |

## Data it exposes

- [browserSharedCookie](https://learn.microsoft.com/graph/api/resources/browsersharedcookie?view=graph-rest-1.0)
- [browserSite](https://learn.microsoft.com/graph/api/resources/browsersite?view=graph-rest-1.0)
- [browserSiteList](https://learn.microsoft.com/graph/api/resources/browsersitelist?view=graph-rest-1.0)
