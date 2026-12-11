# BrowserSiteLists.Read.All

> Allows an app to read the browser site lists configured for your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/BrowserSiteLists.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all browser site lists for your organization
- Description: Allows an app to read all browser site lists configured for your organization, without a signed-in user.
- ID: c5ee1f21-fc7f-4937-9af0-c91648ff9597
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read browser site lists for your organization
- Description: Allows an app to read the browser site lists configured for your organization, on behalf of the signed-in user.
- ID: fb9be2b7-a7fc-4182-aec1-eda4597c43d5
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/edge/internetExplorerMode/siteLists` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteList, Get-MgBetaAdminEdgeInternetExplorerModeSiteList |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteList, Get-MgBetaAdminEdgeInternetExplorerModeSiteList |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sharedCookies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSharedCookie, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSharedCookie |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sharedCookies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSharedCookie, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSharedCookie |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sites` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSite, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSite |
| GET | `/admin/edge/internetExplorerMode/siteLists/{id}/sites/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminEdgeInternetExplorerModeSiteListSite, Get-MgBetaAdminEdgeInternetExplorerModeSiteListSite |

## Data it exposes

- [browserSharedCookie](https://learn.microsoft.com/graph/api/resources/browsersharedcookie?view=graph-rest-1.0)
- [browserSite](https://learn.microsoft.com/graph/api/resources/browsersite?view=graph-rest-1.0)
- [browserSiteList](https://learn.microsoft.com/graph/api/resources/browsersitelist?view=graph-rest-1.0)
