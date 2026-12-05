# Sites.ReadWrite.All

> Allows the application to edit or delete documents and list items in all site collections on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Sites.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write items in all site collections
- Description: Allows the app to create, read, update, and delete documents and list items in all site collections without a signed in user.
- ID: 9492366f-7969-46a4-8d15-ed1a20078fff
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Edit or delete items in all site collections
- Description: Allows the application to edit or delete documents and list items in all site collections on behalf of the signed-in user.
- ID: 89fe6a52-be36-487e-b7d8-d061c450a026
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (619)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| POST | `/copilot/sharepoint/grounding/fetchResources` | beta | Delegated |  | Files.Read (Delegated) |  |
| PATCH | `/devices/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaDeviceExtension |
| POST | `/drive/bundles/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/bundles/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/following/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/following/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/drive/items/{id}` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drive/items/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/items/{id}/children` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/content?format={id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.Read (Delegated) |  |
| GET | `/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/drive/items/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/drive/root:/{id}:/content?format={id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.Read (Delegated) |  |
| GET | `/drive/root:/{id}:/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drive/root:/{id}:/createuploadsession` | beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/drive/root/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/root/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/special/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drive/special/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/drives/{id}` | v1.0, beta | Application, Delegated |  | FileStorageContainer.Selected (Application), Files.Read (Delegated) | Get-MgDrive, Get-MgBetaDrive |
| GET | `/drives/{id}/activities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveActivity |
| POST | `/drives/{id}/cortexdrivebatch` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItem, Get-MgBetaDriveItem |
| PATCH | `/drives/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Update-MgDriveItem, Update-MgBetaDriveItem |
| DELETE | `/drives/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Remove-MgDriveItem, Remove-MgBetaDriveItem |
| PUT | `/drives/{id}/items/{id}:/{id}:/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/drives/{id}/items/{id}:/{id}:/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drives/{id}/items/{id}:/{id}:/createUploadSession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/drives/{id}/items/{id}/activities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemActivity |
| GET | `/drives/{id}/items/{id}/analytics` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemAnalytic |
| GET | `/drives/{id}/items/{id}/analytics/allTime` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemAnalyticTime |
| GET | `/drives/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemAnalyticLastSevenDay |
| POST | `/drives/{id}/items/{id}/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaArchiveDriveItem |
| POST | `/drives/{id}/items/{id}/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) | Set-MgDriveItemSensitivityLabel, Set-MgBetaDriveItemSensitivityLabel |
| GET | `/drives/{id}/items/{id}/capabilities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/checkAccess` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/checkin` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgCheckinDriveItem, Invoke-MgBetaCheckinDriveItem |
| POST | `/drives/{id}/items/{id}/checkout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgCheckoutDriveItem, Invoke-MgBetaCheckoutDriveItem |
| GET | `/drives/{id}/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemChild, Get-MgBetaDriveItemChild |
| POST | `/drives/{id}/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | New-MgDriveItemChild, New-MgBetaDriveItemChild |
| GET | `/drives/{id}/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemContent, Get-MgBetaDriveItemContent |
| PUT | `/drives/{id}/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Set-MgDriveItemContent, Set-MgBetaDriveItemContent |
| GET | `/drives/{id}/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemContentStream |
| PUT | `/drives/{id}/items/{id}/contentStream` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Set-MgBetaDriveItemContentStream |
| POST | `/drives/{id}/items/{id}/copy` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Copy-MgDriveItem, Copy-MgBetaDriveItem |
| POST | `/drives/{id}/items/{id}/createLink` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | New-MgDriveItemLink, New-MgBetaDriveItemLink |
| POST | `/drives/{id}/items/{id}/createuploadsession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) | New-MgDriveItemUploadSession, New-MgBetaDriveItemUploadSession |
| POST | `/drives/{id}/items/{id}/discardCheckout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Remove-MgDriveItemCheckout, Remove-MgBetaDriveItemCheckout |
| GET | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | New-MgBetaDriveItemExtension |
| PATCH | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PATCH | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Update-MgBetaDriveItemExtension |
| DELETE | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Remove-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) | Invoke-MgExtractDriveItemSensitivityLabel, Invoke-MgBetaExtractDriveItemSensitivityLabel |
| POST | `/drives/{id}/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Invoke-MgFollowDriveItem, Invoke-MgBetaFollowDriveItem |
| GET | `/drives/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemActivityByInterval |
| POST | `/drives/{id}/items/{id}/invite` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgInviteDriveItem, Invoke-MgBetaInviteDriveItem |
| POST | `/drives/{id}/items/{id}/lock` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Lock-MgBetaDriveItem |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/officeActivities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/drives/{id}/items/{id}/officeActivities` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/drives/{id}/items/{id}/permanentDelete` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Remove-MgDriveItemPermanent, Remove-MgBetaDriveItemPermanent |
| GET | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | New-MgDriveItemPermission, New-MgBetaDriveItemPermission |
| GET | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| PATCH | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Update-MgDriveItemPermission, Update-MgBetaDriveItemPermission |
| DELETE | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Remove-MgDriveItemPermission, Remove-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/permissions/{id}/revokeGrants` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Revoke-MgBetaDriveItemPermissionGrant |
| POST | `/drives/{id}/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Invoke-MgPreviewDriveItem, Invoke-MgBetaPreviewDriveItem |
| POST | `/drives/{id}/items/{id}/releaseLock` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Publish-MgBetaDriveItemLock |
| PATCH | `/drives/{id}/items/{id}/retentionLabel` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) | Update-MgDriveItemRetentionLabel, Update-MgBetaDriveItemRetentionLabel |
| DELETE | `/drives/{id}/items/{id}/retentionLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) | Remove-MgDriveItemRetentionLabel, Remove-MgBetaDriveItemRetentionLabel |
| GET | `/drives/{id}/items/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/drives/{id}/items/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/drives/{id}/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemThumbnail, Get-MgBetaDriveItemThumbnail |
| POST | `/drives/{id}/items/{id}/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaUnarchiveDriveItem |
| GET | `/drives/{id}/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemVersionContent, Get-MgBetaDriveItemVersionContent |
| POST | `/drives/{id}/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Restore-MgDriveItemVersion, Restore-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/drives/{id}/items/{id}/versions/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/list/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/querycortexitemsnippetsinbatch` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/root:/{id}:/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/drives/{id}/root:/{id}:/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/drives/{id}/root:/{id}:/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/root:/{id}/assignsensitivitylabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/drives/{id}/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/root/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaArchiveDriveRoot |
| GET | `/drives/{id}/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveRootDelta, Get-MgBetaDriveRootDelta |
| GET | `/drives/{id}/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Search-MgDriveRoot, Search-MgBetaDriveRoot |
| GET | `/drives/{id}/root/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/root/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Invoke-MgBetaUnarchiveDriveRoot |
| GET | `/groups/{id}/drive` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgGroupDefaultDrive, Get-MgBetaGroupDefaultDrive |
| GET | `/groups/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/groups/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/groups/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/groups/{id}/drive/items/{id}:/{id}:/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/groups/{id}/drive/items/{id}:/{id}:/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}:/{id}:/createUploadSession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/groups/{id}/drive/items/{id}/checkin` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/checkout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PUT | `/groups/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PUT | `/groups/{id}/drive/items/{id}/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/copy` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/createLink` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/createuploadsession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/discardCheckout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| POST | `/groups/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/invite` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/permissions/{id}/revokeGrants` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| DELETE | `/groups/{id}/drive/items/{id}/retentionLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/groups/{id}/drive/items/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/root:/{id}:/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/groups/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/root:/{id}/assignsensitivitylabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/groups/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drives` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgGroupDrive, Get-MgBetaGroupDrive |
| POST | `/groups/{id}/events` | beta | Delegated | Delegated |  | New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaGroupExtension |
| GET | `/groups/{id}/sites/root` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | beta | Delegated | Delegated |  | Invoke-MgBetaReplyGroupThreadPost |
| GET | `/me/drive` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/me/drive/following` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| DELETE | `/me/drive/following/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/me/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/me/drive/items/{id}:/{id}:/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/me/drive/items/{id}:/{id}:/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}:/{id}:/createUploadSession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/me/drive/items/{id}/capabilities` | v1.0, beta | Delegated |  | Files.Read.All (Delegated) |  |
| POST | `/me/drive/items/{id}/checkin` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/checkout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PUT | `/me/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/content?format={id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PUT | `/me/drive/items/{id}/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/copy` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/createLink` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/createuploadsession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/discardCheckout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/extensions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/extensions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| POST | `/me/drive/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/invite` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/officeActivities` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| PATCH | `/me/drive/items/{id}/officeActivities` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/permissions/{id}/revokeGrants` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| DELETE | `/me/drive/items/{id}/retentionLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/me/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/me/drive/items/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/me/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/unfollow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/me/drive/items/{id}/versions/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| DELETE | `/me/drive/items/{id}/workbook/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/items/{id}/workbook/worksheets/{id}/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite.Selected (Delegated) |  |
| GET | `/me/drive/recent` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| PUT | `/me/drive/root:/{id}` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/root:/{id}:/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/me/drive/root:/{id}:/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/content?format={id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/root:/{id}:/createuploadsession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/me/drive/root:/{id}:/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| DELETE | `/me/drive/root:/{id}:/workbook/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/root:/{id}:/workbook/worksheets/{id}/names/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite.Selected (Delegated) |  |
| POST | `/me/drive/root:/{id}/assignsensitivitylabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/me/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/me/drive/root:/foldera/fileb.txt:/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/me/drive/root:/foldera/fileb.txt:/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/root/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/root/children` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/sharedWithMe` | v1.0, beta | Delegated |  | Files.Read.All (Delegated) |  |
| GET | `/me/drive/special/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/special/{id}/children` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/followedSites` | v1.0, beta | Delegated |  | Sites.Read.All (Delegated) | Get-MgUserFollowedSite, Get-MgBetaUserFollowedSite |
| GET | `/me/insights/shared` | v1.0, beta | Delegated |  | Sites.Read.All (Delegated) | Get-MgUserInsightShared, Get-MgBetaUserInsightShared |
| GET | `/me/insights/trending` | v1.0, beta | Delegated |  | Sites.Read.All (Delegated) | Get-MgUserInsightTrending, Get-MgBetaUserInsightTrending |
| GET | `/me/insights/used` | v1.0, beta | Delegated |  | Sites.Read.All (Delegated) | Get-MgUserInsightUsed, Get-MgBetaUserInsightUsed |
| PATCH | `/organization/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaOrganizationExtension |
| GET | `/shares/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Get-MgShareSharedDriveItemSharedDriveItem, Get-MgBetaShareSharedDriveItemSharedDriveItem |
| GET | `/shares/{id}/driveitem` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Get-MgShareDriveItem, Get-MgBetaShareDriveItem |
| POST | `/shares/{id}/driveItem/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/shares/{id}/driveItem/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgShareDriveItemContent, Get-MgBetaShareDriveItemContent |
| GET | `/shares/{id}/driveItem/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaShareDriveItemContentStream |
| POST | `/shares/{id}/driveItem/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/shares/{id}/driveItem/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/shares/{id}/permission/grant` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) | Grant-MgSharePermission, Grant-MgBetaSharePermission |
| POST | `/shares/{id}/root/archive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/shares/{id}/root/unarchive` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites` | v1.0, beta | Application |  | Sites.Read.All (Application) | Get-MgSite, Get-MgBetaSite |
| GET | `/sites?search={id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSite, Get-MgBetaSite |
| GET | `/sites/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSite, Get-MgBetaSite |
| GET | `/sites/{id}:/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/analytics` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteAnalytic |
| GET | `/sites/{id}/analytics/allTime` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteAnalyticTime |
| GET | `/sites/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteAnalyticLastSevenDay |
| GET | `/sites/{id}/columns` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteColumn, Get-MgBetaSiteColumn |
| GET | `/sites/{id}/columns/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteColumn, Get-MgBetaSiteColumn |
| GET | `/sites/{id}/contentModels/{id}` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/contentModels/{id}/getAppliedDrives` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/contentModels/getByName` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/contentTypes` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteContentType, Get-MgBetaSiteContentType |
| GET | `/sites/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteContentType, Get-MgBetaSiteContentType |
| GET | `/sites/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteContentTypeColumn, Get-MgBetaSiteContentTypeColumn |
| GET | `/sites/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteContentTypeColumn, Get-MgBetaSiteContentTypeColumn |
| POST | `/sites/{id}/contentTypes/{id}/copyToDefaultContentLocation` | v1.0, beta | Application, Delegated | Application, Delegated |  | Copy-MgSiteContentTypeToDefaultContentLocation, Copy-MgBetaSiteContentTypeToDefaultContentLocation |
| GET | `/sites/{id}/documentProcessingJobs/{id}` | beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/drive` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteDefaultDrive, Get-MgBetaSiteDefaultDrive |
| GET | `/sites/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/sites/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/sites/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/sites/{id}/drive/items/{id}:/{id}:/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PUT | `/sites/{id}/drive/items/{id}:/{id}:/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}:/{id}:/createUploadSession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/drive/items/{id}/capabilities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/checkin` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/checkout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PUT | `/sites/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PUT | `/sites/{id}/drive/items/{id}/contentStream` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/copy` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/createLink` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/createuploadsession` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/discardCheckout` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| POST | `/sites/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/invite` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/officeActivities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/sites/{id}/drive/items/{id}/officeActivities` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| PATCH | `/sites/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/sites/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/permissions/{id}/revokeGrants` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/sites/{id}/drive/items/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}/appendContent` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/root:/{id}:/assignSensitivityLabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/sites/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/root:/{id}/assignsensitivitylabel` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| POST | `/sites/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drives` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteDrive, Get-MgBetaSiteDrive |
| GET | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PATCH | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| DELETE | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.Read.All (Application), Mail.Read (Delegated) |  |
| POST | `/sites/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.ReadWrite.All (Application), Files.ReadWrite (Delegated) |  |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteActivityByInterval |
| GET | `/sites/{id}/getApplicableContentTypesForList` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| GET | `/sites/{id}/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) |  |
| POST | `/sites/{id}/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/lists` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteList, Get-MgBetaSiteList |
| POST | `/sites/{id}/lists` | v1.0, beta | Application |  | Sites.Manage.All (Application) | New-MgSiteList, New-MgBetaSiteList |
| GET | `/sites/{id}/lists/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteList, Get-MgBetaSiteList |
| GET | `/sites/{id}/lists/{id}?expand=columns,items(expand=fields)` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteList, Get-MgBetaSiteList |
| GET | `/sites/{id}/lists/{id}/activities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteListActivity |
| GET | `/sites/{id}/lists/{id}/columns` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListColumn, Get-MgBetaSiteListColumn |
| GET | `/sites/{id}/lists/{id}/columns/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListColumn, Get-MgBetaSiteListColumn |
| GET | `/sites/{id}/lists/{id}/contentTypes` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListContentType, Get-MgBetaSiteListContentType |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListContentType, Get-MgBetaSiteListContentType |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListContentTypeColumn, Get-MgBetaSiteListContentTypeColumn |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated |  | Sites.Read.All (Application) | Get-MgSiteListContentTypeColumn, Get-MgBetaSiteListContentTypeColumn |
| GET | `/sites/{id}/lists/{id}/drive/root/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |

219 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [baseSitePage](https://learn.microsoft.com/graph/api/resources/basesitepage?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [canvasLayout](https://learn.microsoft.com/graph/api/resources/canvaslayout?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contentModel](https://learn.microsoft.com/graph/api/resources/contentmodel?view=graph-rest-1.0)
- [contentModelUsage](https://learn.microsoft.com/graph/api/resources/contentmodelusage?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [createFromPageTemplate](https://learn.microsoft.com/graph/api/resources/createfromtemplate?view=graph-rest-1.0)
- [deleted](https://learn.microsoft.com/graph/api/resources/deleted?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [documentSetVersion](https://learn.microsoft.com/graph/api/resources/documentsetversion?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [driveItemVersion](https://learn.microsoft.com/graph/api/resources/driveitemversion?view=graph-rest-1.0)
- [driveRecipient](https://learn.microsoft.com/graph/api/resources/driverecipient?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extractSensitivityLabelsResult](https://learn.microsoft.com/graph/api/resources/extractsensitivitylabelsresult?view=graph-rest-1.0)
- [fieldValueSet](https://learn.microsoft.com/graph/api/resources/fieldvalueset?view=graph-rest-1.0)
- [File](https://learn.microsoft.com/graph/api/resources/file?view=graph-rest-1.0)
- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [horizontalSectionColumn](https://learn.microsoft.com/graph/api/resources/horizontalsectioncolumn?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [resourceVisualization](https://learn.microsoft.com/graph/api/resources/insights-resourcevisualization?view=graph-rest-1.0)
- [sharedInsight](https://learn.microsoft.com/graph/api/resources/insights-shared?view=graph-rest-1.0)
- [sharingDetail](https://learn.microsoft.com/graph/api/resources/insights-sharingdetail?view=graph-rest-1.0)
- [trending](https://learn.microsoft.com/graph/api/resources/insights-trending?view=graph-rest-1.0)
- [usedInsight](https://learn.microsoft.com/graph/api/resources/insights-used?view=graph-rest-1.0)
- [itemActivity](https://learn.microsoft.com/graph/api/resources/itemactivity?view=graph-rest-1.0)
- [itemActivityStat](https://learn.microsoft.com/graph/api/resources/itemactivitystat?view=graph-rest-1.0)
- [itemAnalytics](https://learn.microsoft.com/graph/api/resources/itemanalytics?view=graph-rest-1.0)
- [itemReference](https://learn.microsoft.com/graph/api/resources/itemreference?view=graph-rest-1.0)
- [itemRetentionLabel](https://learn.microsoft.com/graph/api/resources/itemretentionlabel?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [ListItemVersion](https://learn.microsoft.com/graph/api/resources/listitemversion?view=graph-rest-1.0)
- [lockInfo](https://learn.microsoft.com/graph/api/resources/lockinfo?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [newsLinkPage](https://learn.microsoft.com/graph/api/resources/newslinkpage?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [pageTemplate](https://learn.microsoft.com/graph/api/resources/pagetemplate?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [recycleBin](https://learn.microsoft.com/graph/api/resources/recyclebin?view=graph-rest-1.0)
- [recycleBinItem](https://learn.microsoft.com/graph/api/resources/recyclebinitem?view=graph-rest-1.0)
- [remoteItem](https://learn.microsoft.com/graph/api/resources/remoteitem?view=graph-rest-1.0)
- [retentionLabelSettings](https://learn.microsoft.com/graph/api/resources/retentionlabelsettings?view=graph-rest-1.0)
- [richLongRunningOperation](https://learn.microsoft.com/graph/api/resources/richlongrunningoperation?view=graph-rest-1.0)
- [saveAsTemplate](https://learn.microsoft.com/graph/api/resources/saveastemplate?view=graph-rest-1.0)
- [sharedDriveItem](https://learn.microsoft.com/graph/api/resources/shareddriveitem?view=graph-rest-1.0)
- [sharePointGroup](https://learn.microsoft.com/graph/api/resources/sharepointgroup?view=graph-rest-1.0)
- [sharingInvitation](https://learn.microsoft.com/graph/api/resources/sharinginvitation?view=graph-rest-1.0)
- [sharingLink](https://learn.microsoft.com/graph/api/resources/sharinglink?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [sitePage](https://learn.microsoft.com/graph/api/resources/sitepage?view=graph-rest-1.0)
- [siteSettings](https://learn.microsoft.com/graph/api/resources/sitesettings?view=graph-rest-1.0)
- [standardWebPart](https://learn.microsoft.com/graph/api/resources/standardwebpart?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [systemfacet](https://learn.microsoft.com/graph/api/resources/systemfacet?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [textWebPart](https://learn.microsoft.com/graph/api/resources/textwebpart?view=graph-rest-1.0)
- [Thumbnail](https://learn.microsoft.com/graph/api/resources/thumbnail?view=graph-rest-1.0)
- [ThumbnailSet](https://learn.microsoft.com/graph/api/resources/thumbnailset?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [titleArea](https://learn.microsoft.com/graph/api/resources/titlearea?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [uploadSession](https://learn.microsoft.com/graph/api/resources/uploadsession?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [verticalSection](https://learn.microsoft.com/graph/api/resources/verticalsection?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
- [webPartPosition](https://learn.microsoft.com/graph/api/resources/webpartposition?view=graph-rest-1.0)
- [workbookNamedItem](https://learn.microsoft.com/graph/api/resources/workbooknameditem?view=graph-rest-1.0)
