# Sites.Manage.All

> Allows the application to create or delete document libraries and lists in all site collections on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Sites.Manage.All.html
Last changed: 2026-12-05 (10 APIs added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Create, edit, and delete items and lists in all site collections
- Description: Allows the app to create or delete document libraries and lists in all site collections without a signed in user.
- ID: 0c0bf378-bf22-4481-8f81-9e89a9b4960a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Create, edit, and delete items and lists in all site collections
- Description: Allows the application to create or delete document libraries and lists in all site collections on behalf of the signed-in user.
- ID: 65e50fdc-43b7-4915-933e-e8138f11f40a
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (166)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/copilot/sharepoint/grounding/fetchResources` | beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drive/bundles/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/bundles/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/following/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/following/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/items/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/items/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/root/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/root/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/special/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/special/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drives/{id}/items/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaArchiveDriveItem |
| POST | `/drives/{id}/items/{id}/checkAccess` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | New-MgBetaDriveItemExtension |
| PATCH | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PATCH | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Update-MgBetaDriveItemExtension |
| DELETE | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Remove-MgBetaDriveItemExtension |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | New-MgDriveItemPermission, New-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaUnarchiveDriveItem |
| GET | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/root/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaArchiveDriveRoot |
| POST | `/drives/{id}/root/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaUnarchiveDriveRoot |
| GET | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/items/{id}/workbook/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/items/{id}/workbook/worksheets/{id}/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite.Selected (Delegated) |  |
| DELETE | `/me/drive/root:/{id}:/workbook/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/root:/{id}:/workbook/worksheets/{id}/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite.Selected (Delegated) |  |
| GET | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/shares/{id}/driveItem/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/shares/{id}/driveItem/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/shares/{id}/root/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/shares/{id}/root/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteColumn, Get-MgBetaSiteColumn |
| POST | `/sites/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSiteColumn, New-MgBetaSiteColumn |
| GET | `/sites/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteColumn, Get-MgBetaSiteColumn |
| PATCH | `/sites/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSiteColumn, Update-MgBetaSiteColumn |
| DELETE | `/sites/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSiteColumn, Remove-MgBetaSiteColumn |
| GET | `/sites/{id}/contentModels/{id}` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| POST | `/sites/{id}/contentModels/{id}/applyToDrive` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/contentModels/{id}/getAppliedDrives` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| POST | `/sites/{id}/contentModels/{id}/removeFromDrive` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/contentModels/getByName` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/contentTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentType, Get-MgBetaSiteContentType |
| POST | `/sites/{id}/contentTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSiteContentType, New-MgBetaSiteContentType |
| GET | `/sites/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentType, Get-MgBetaSiteContentType |
| PATCH | `/sites/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSiteContentType, Update-MgBetaSiteContentType |
| DELETE | `/sites/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSiteContentType, Remove-MgBetaSiteContentType |
| POST | `/sites/{id}/contentTypes/{id}/associateWithHubSites` | v1.0, beta | Application, Delegated | Application, Delegated |  | Join-MgSiteContentTypeWithHubSite, Join-MgBetaSiteContentTypeWithHubSite |
| GET | `/sites/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentTypeColumn, Get-MgBetaSiteContentTypeColumn |
| POST | `/sites/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSiteContentTypeColumn, New-MgBetaSiteContentTypeColumn |
| GET | `/sites/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentTypeColumn, Get-MgBetaSiteContentTypeColumn |
| PATCH | `/sites/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSiteContentTypeColumn, Update-MgBetaSiteContentTypeColumn |
| DELETE | `/sites/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSiteContentTypeColumn, Remove-MgBetaSiteContentTypeColumn |
| POST | `/sites/{id}/contentTypes/{id}/copyToDefaultContentLocation` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Copy-MgSiteContentTypeToDefaultContentLocation, Copy-MgBetaSiteContentTypeToDefaultContentLocation |
| POST | `/sites/{id}/contentTypes/addCopyFromContentTypeHub` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgSiteContentTypeCopyFromContentTypeHub, Add-MgBetaSiteContentTypeCopyFromContentTypeHub |
| GET | `/sites/{id}/contentTypes/getCompatibleHubContentTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentTypeCompatibleHubContentType, Get-MgBetaSiteContentTypeCompatibleHubContentType |
| POST | `/sites/{id}/documentProcessingJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/documentProcessingJobs/{id}` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PATCH | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.Read.All (Application), Mail.Read (Delegated) |  |
| POST | `/sites/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Mail.ReadWrite (Delegated) |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Mail.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/getApplicableContentTypesForList` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| POST | `/sites/{id}/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| POST | `/sites/{id}/lists` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSiteList, New-MgBetaSiteList |
| GET | `/sites/{id}/lists/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListColumn, Get-MgBetaSiteListColumn |
| POST | `/sites/{id}/lists/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSiteListColumn, New-MgBetaSiteListColumn |
| GET | `/sites/{id}/lists/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListColumn, Get-MgBetaSiteListColumn |
| PATCH | `/sites/{id}/lists/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSiteListColumn, Update-MgBetaSiteListColumn |
| DELETE | `/sites/{id}/lists/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSiteListColumn, Remove-MgBetaSiteListColumn |
| GET | `/sites/{id}/lists/{id}/contentTypes` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListContentType, Get-MgBetaSiteListContentType |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentType, Get-MgBetaSiteListContentType |
| PATCH | `/sites/{id}/lists/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSiteListContentType, Update-MgBetaSiteListContentType |
| DELETE | `/sites/{id}/lists/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSiteListContentType, Remove-MgBetaSiteListContentType |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentTypeColumn, Get-MgBetaSiteListContentTypeColumn |
| POST | `/sites/{id}/lists/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSiteListContentTypeColumn, New-MgBetaSiteListContentTypeColumn |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentTypeColumn, Get-MgBetaSiteListContentTypeColumn |
| PATCH | `/sites/{id}/lists/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSiteListContentTypeColumn, Update-MgBetaSiteListContentTypeColumn |
| DELETE | `/sites/{id}/lists/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSiteListContentTypeColumn, Remove-MgBetaSiteListContentTypeColumn |
| POST | `/sites/{id}/lists/{id}/contentTypes/addCopy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgSiteListContentTypeCopy, Add-MgBetaSiteListContentTypeCopy |
| POST | `/sites/{id}/lists/{id}/contentTypes/addCopyFromContentTypeHub` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgSiteListContentTypeCopyFromContentTypeHub, Add-MgBetaSiteListContentTypeCopyFromContentTypeHub |
| GET | `/sites/{id}/lists/{id}/contentTypes/getCompatibleHubContentTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentTypeCompatibleHubContentType, Get-MgBetaSiteListContentTypeCompatibleHubContentType |
| GET | `/sites/{id}/lists/{id}/items/{id}` | v1.0, beta | Application |  | Sites.Read.All (Application) | Get-MgSiteListItem, Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items/{id}?expand=fields` | beta | Application |  | Sites.Read.All (Application) | Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items/{id}?expand=fields(select=Column1,Column2)` | beta | Application |  | Sites.Read.All (Application) | Get-MgBetaSiteListItem |
| DELETE | `/sites/{id}/lists/{id}/items/{id}/{id}` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListItemDocumentSetVersion, Get-MgBetaSiteListItemDocumentSetVersion |
| POST | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | New-MgSiteListItemDocumentSetVersion, New-MgBetaSiteListItemDocumentSetVersion |
| GET | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListItemDocumentSetVersion, Get-MgBetaSiteListItemDocumentSetVersion |
| DELETE | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions/{id}` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Remove-MgSiteListItemDocumentSetVersion, Remove-MgBetaSiteListItemDocumentSetVersion |
| POST | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions/{id}/restore` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Restore-MgSiteListItemDocumentSetVersion, Restore-MgBetaSiteListItemDocumentSetVersion |
| GET | `/sites/{id}/lists/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListItemPermission, Get-MgBetaSiteListItemPermission |
| POST | `/sites/{id}/lists/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | New-MgSiteListItemPermission, New-MgBetaSiteListItemPermission |
| GET | `/sites/{id}/lists/{id}/items/{id}/permissions/{id}` | beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgBetaSiteListItemPermission |
| PATCH | `/sites/{id}/lists/{id}/items/{id}/permissions/{id}` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Update-MgBetaSiteListItemPermission |
| DELETE | `/sites/{id}/lists/{id}/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Remove-MgSiteListItemPermission, Remove-MgBetaSiteListItemPermission |
| POST | `/sites/{id}/lists/{id}/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Restore-MgSiteListItemVersion, Restore-MgBetaSiteListItemVersion |
| GET | `/sites/{id}/lists/{id}/operations` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListOperation, Get-MgBetaSiteListOperation |
| GET | `/sites/{id}/lists/{id}/operations/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListOperation, Get-MgBetaSiteListOperation |
| GET | `/sites/{id}/lists/{id}/permissions` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListPermission, Get-MgBetaSiteListPermission |
| POST | `/sites/{id}/lists/{id}/permissions` | v1.0 | Application, Delegated |  | Sites.ReadWrite.All (Application) | New-MgSiteListPermission |
| GET | `/sites/{id}/lists/{id}/permissions/` | beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgBetaSiteListPermission |
| GET | `/sites/{id}/lists/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListPermission, Get-MgBetaSiteListPermission |
| PATCH | `/sites/{id}/lists/{id}/permissions/{id}` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Update-MgBetaSiteListPermission |
| DELETE | `/sites/{id}/lists/{id}/permissions/{id}` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) | Remove-MgBetaSiteListPermission |
| GET | `/sites/{id}/operations` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteOperation, Get-MgBetaSiteOperation |
| GET | `/sites/{id}/operations/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteOperation, Get-MgBetaSiteOperation |
| POST | `/sites/{id}/pages/{id}/saveAsTemplate` | v1.0, beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| POST | `/sites/{id}/pages/createFromTemplate` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/pageTemplates` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| POST | `/sites/{id}/pageTemplates` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/pageTemplates/{id}` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| PATCH | `/sites/{id}/pageTemplates/{id}` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| DELETE | `/sites/{id}/pageTemplates/{id}` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/pageTemplates/microsoft.graph.pageTemplate` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/delta` | v1.0, beta | Application |  | Sites.Read.All (Application) | Get-MgSiteDelta, Get-MgBetaSiteDelta |
| POST | `/sites/f2d90359-865b-4b6c-8848-d2722dd630e5/lists/1d702d60-503c-4924-abfd-028c65fc89ed/permissions` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| POST | `/sites/id/contenttypes/id/copytodefaultcontentlocation` | beta | Application, Delegated |  | Sites.ReadWrite.All (Application) |  |
| GET | `/users/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/users/{id}/drive/items/{id}/workbook/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/users/{id}/drive/items/{id}/workbook/worksheets/{id}/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite.Selected (Delegated) |  |
| DELETE | `/users/{id}/drive/root:/{id}:/workbook/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/users/{id}/drive/root:/{id}:/workbook/worksheets/{id}/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite.Selected (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [contentModel](https://learn.microsoft.com/graph/api/resources/contentmodel?view=graph-rest-1.0)
- [contentModelUsage](https://learn.microsoft.com/graph/api/resources/contentmodelusage?view=graph-rest-1.0)
- [contentType](https://learn.microsoft.com/graph/api/resources/contenttype?view=graph-rest-1.0)
- [createFromPageTemplate](https://learn.microsoft.com/graph/api/resources/createfromtemplate?view=graph-rest-1.0)
- [documentProcessingJob](https://learn.microsoft.com/graph/api/resources/documentprocessingjob?view=graph-rest-1.0)
- [documentSetVersion](https://learn.microsoft.com/graph/api/resources/documentsetversion?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [File](https://learn.microsoft.com/graph/api/resources/file?view=graph-rest-1.0)
- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [itemReference](https://learn.microsoft.com/graph/api/resources/itemreference?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [pageTemplate](https://learn.microsoft.com/graph/api/resources/pagetemplate?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [richLongRunningOperation](https://learn.microsoft.com/graph/api/resources/richlongrunningoperation?view=graph-rest-1.0)
- [sharePointGroup](https://learn.microsoft.com/graph/api/resources/sharepointgroup?view=graph-rest-1.0)
- [SharePointIds](https://learn.microsoft.com/graph/api/resources/sharepointids?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [sitePage](https://learn.microsoft.com/graph/api/resources/sitepage?view=graph-rest-1.0)
- [workbookNamedItem](https://learn.microsoft.com/graph/api/resources/workbooknameditem?view=graph-rest-1.0)
