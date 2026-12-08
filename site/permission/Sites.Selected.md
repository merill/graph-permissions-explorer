# Sites.Selected

> Allow the application to access a subset of site collections on behalf of the signed-in user.  The specific site collections and the permissions granted will be configured in SharePoint Online.

Source: https://graphpermissions.merill.net/permission/Sites.Selected.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Access selected site collections
- Description: Allow the application to access a subset of site collections without a signed in user.  The specific site collections and the permissions granted will be configured in SharePoint Online.
- ID: 883ea226-0bf2-4a8f-9f9d-92c9162a727d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Access selected Sites, on behalf of the signed-in user
- Description: Allow the application to access a subset of site collections on behalf of the signed-in user.  The specific site collections and the permissions granted will be configured in SharePoint Online.
- ID: f89c84ef-20d0-4b54-87e9-02e856d66d53
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) | New-MgDriveItemPermission, New-MgBetaDriveItemPermission |
| POST | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| DELETE | `/sites/{id}/lists/{id}/items/{id}/{id}` | beta | Application, Delegated |  | Sites.ReadWrite.All (Delegated) |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Delegated) | Get-MgSiteListItemDocumentSetVersion, Get-MgBetaSiteListItemDocumentSetVersion |
| POST | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Delegated) | New-MgSiteListItemDocumentSetVersion, New-MgBetaSiteListItemDocumentSetVersion |
| GET | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Delegated) | Get-MgSiteListItemDocumentSetVersion, Get-MgBetaSiteListItemDocumentSetVersion |
| DELETE | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions/{id}` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Delegated) | Remove-MgSiteListItemDocumentSetVersion, Remove-MgBetaSiteListItemDocumentSetVersion |
| POST | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions/{id}/restore` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Delegated) | Restore-MgSiteListItemDocumentSetVersion, Restore-MgBetaSiteListItemDocumentSetVersion |
| POST | `/users/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |

## Data it exposes

- [documentSetVersion](https://learn.microsoft.com/graph/api/resources/documentsetversion?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [sharePointGroup](https://learn.microsoft.com/graph/api/resources/sharepointgroup?view=graph-rest-1.0)
