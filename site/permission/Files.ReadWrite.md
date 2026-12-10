# Files.ReadWrite

> Allows the app to read, create, update and delete the signed-in user's files.

Source: https://graphpermissions.merill.net/permission/Files.ReadWrite.html
Last changed: 2026-12-05 (634 APIs added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Have full access to user files
- Description: Allows the app to read, create, update and delete the signed-in user's files.
- ID: 5c28f0bf-8a70-41f1-8ab2-9032436ddb65
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

For personal accounts, *Files.ReadWrite* also grant access to files shared with the signed-in user.

## APIs (1668)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| POST | `/copilot/sharepoint/grounding/fetchResources` | beta | Delegated |  | Files.Read (Delegated) |  |
| PATCH | `/devices/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaDeviceExtension |
| POST | `/drive/bundles/{id}/archive` | beta | Delegated | Delegated |  |  |
| POST | `/drive/bundles/{id}/unarchive` | beta | Delegated | Delegated |  |  |
| POST | `/drive/following/{id}/archive` | beta | Delegated | Delegated |  |  |
| POST | `/drive/following/{id}/unarchive` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}` | beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drive/items/{id}/archive` | beta | Delegated | Delegated |  |  |
| POST | `/drive/items/{id}/children` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drive/items/{id}/contentStream` | beta | Delegated |  | Files.Read (Delegated) |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/streams` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/streams/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/streams/{id}/content` | beta | Delegated | Delegated |  |  |
| POST | `/drive/items/{id}/unarchive` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/workbook/comments/{id}/replies/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/drive/root:/{id}:/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drive/root:/{id}:/contentStream` | beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drive/root:/{id}:/createuploadsession` | beta | Delegated | Delegated |  |  |
| POST | `/drive/root/archive` | beta | Delegated | Delegated |  |  |
| POST | `/drive/root/unarchive` | beta | Delegated | Delegated |  |  |
| POST | `/drive/special/{id}/archive` | beta | Delegated | Delegated |  |  |
| POST | `/drive/special/{id}/unarchive` | beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgDrive, Get-MgBetaDrive |
| GET | `/drives/{id}/activities` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgBetaDriveActivity |
| POST | `/drives/{id}/cortexdrivebatch` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItem, Get-MgBetaDriveItem |
| POST | `/drives/{id}/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/drives/{id}/items/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDriveItem, Update-MgBetaDriveItem |
| DELETE | `/drives/{id}/items/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDriveItem, Remove-MgBetaDriveItem |
| PUT | `/drives/{id}/items/{id}:/{id}:/content` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/drives/{id}/items/{id}:/{id}:/contentStream` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/items/{id}:/{id}:/createUploadSession` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/activities` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgBetaDriveItemActivity |
| GET | `/drives/{id}/items/{id}/analytics` | beta | Delegated |  | Files.Read (Delegated) | Get-MgBetaDriveItemAnalytic |
| GET | `/drives/{id}/items/{id}/analytics/allTime` | v1.0 | Delegated |  | Files.Read (Delegated) | Get-MgDriveItemAnalyticTime |
| GET | `/drives/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Delegated |  | Files.Read (Delegated) | Get-MgDriveItemAnalyticLastSevenDay |
| POST | `/drives/{id}/items/{id}/archive` | beta | Delegated | Delegated |  | Invoke-MgBetaArchiveDriveItem |
| GET | `/drives/{id}/items/{id}/capabilities` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/checkAccess` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/checkin` | v1.0, beta | Delegated | Delegated |  | Invoke-MgCheckinDriveItem, Invoke-MgBetaCheckinDriveItem |
| POST | `/drives/{id}/items/{id}/checkout` | v1.0, beta | Delegated | Delegated |  | Invoke-MgCheckoutDriveItem, Invoke-MgBetaCheckoutDriveItem |
| GET | `/drives/{id}/items/{id}/children` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemChild, Get-MgBetaDriveItemChild |
| POST | `/drives/{id}/items/{id}/children` | v1.0, beta | Delegated | Delegated |  | New-MgDriveItemChild, New-MgBetaDriveItemChild |
| GET | `/drives/{id}/items/{id}/content` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemContent, Get-MgBetaDriveItemContent |
| PUT | `/drives/{id}/items/{id}/content` | v1.0, beta | Delegated | Delegated |  | Set-MgDriveItemContent, Set-MgBetaDriveItemContent |
| GET | `/drives/{id}/items/{id}/contentStream` | beta | Delegated | Delegated |  | Get-MgBetaDriveItemContentStream |
| PUT | `/drives/{id}/items/{id}/contentStream` | beta | Delegated | Delegated |  | Set-MgBetaDriveItemContentStream |
| POST | `/drives/{id}/items/{id}/copy` | v1.0, beta | Delegated | Delegated |  | Copy-MgDriveItem, Copy-MgBetaDriveItem |
| POST | `/drives/{id}/items/{id}/createLink` | v1.0, beta | Delegated | Delegated |  | New-MgDriveItemLink, New-MgBetaDriveItemLink |
| POST | `/drives/{id}/items/{id}/createuploadsession` | v1.0, beta | Delegated | Delegated |  | New-MgDriveItemUploadSession, New-MgBetaDriveItemUploadSession |
| POST | `/drives/{id}/items/{id}/discardCheckout` | v1.0, beta | Delegated | Delegated |  | Remove-MgDriveItemCheckout, Remove-MgBetaDriveItemCheckout |
| GET | `/drives/{id}/items/{id}/extensions` | beta | Delegated |  | Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extensions` | beta | Delegated | Delegated |  | New-MgBetaDriveItemExtension |
| PATCH | `/drives/{id}/items/{id}/extensions` | beta | Delegated | Delegated |  |  |
| DELETE | `/drives/{id}/items/{id}/extensions` | beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/extensions/{id}` | beta | Delegated |  | Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/drives/{id}/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaDriveItemExtension |
| DELETE | `/drives/{id}/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/follow` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Invoke-MgFollowDriveItem, Invoke-MgBetaFollowDriveItem |
| GET | `/drives/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgBetaDriveItemActivityByInterval |
| POST | `/drives/{id}/items/{id}/invite` | v1.0, beta | Delegated | Delegated |  | Invoke-MgInviteDriveItem, Invoke-MgBetaInviteDriveItem |
| POST | `/drives/{id}/items/{id}/lock` | beta | Delegated | Delegated |  | Lock-MgBetaDriveItem |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/officeActivities` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/drives/{id}/items/{id}/officeActivities` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/items/{id}/permanentDelete` | v1.0, beta | Delegated | Delegated |  | Remove-MgDriveItemPermanent, Remove-MgBetaDriveItemPermanent |
| GET | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  | New-MgDriveItemPermission, New-MgBetaDriveItemPermission |
| GET | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| PATCH | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDriveItemPermission, Update-MgBetaDriveItemPermission |
| DELETE | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDriveItemPermission, Remove-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/permissions/{id}/revokeGrants` | v1.0, beta | Delegated | Delegated |  | Revoke-MgDriveItemPermissionGrant, Revoke-MgBetaDriveItemPermissionGrant |
| POST | `/drives/{id}/items/{id}/preview` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Invoke-MgPreviewDriveItem, Invoke-MgBetaPreviewDriveItem |
| POST | `/drives/{id}/items/{id}/releaseLock` | beta | Delegated | Delegated |  | Publish-MgBetaDriveItemLock |
| GET | `/drives/{id}/items/{id}/thumbnails` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgDriveItemThumbnail, Get-MgBetaDriveItemThumbnail |
| POST | `/drives/{id}/items/{id}/unarchive` | beta | Delegated | Delegated |  | Invoke-MgBetaUnarchiveDriveItem |
| GET | `/drives/{id}/items/{id}/versions` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgDriveItemVersionContent, Get-MgBetaDriveItemVersionContent |
| POST | `/drives/{id}/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Delegated | Delegated |  | Restore-MgDriveItemVersion, Restore-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/list/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/querycortexitemsnippetsinbatch` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/children` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/root/archive` | beta | Delegated | Delegated |  | Invoke-MgBetaArchiveDriveRoot |
| GET | `/drives/{id}/root/delta` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgDriveRootDelta, Get-MgBetaDriveRootDelta |
| GET | `/drives/{id}/root/search(q='{id}')` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Search-MgDriveRoot, Search-MgBetaDriveRoot |
| GET | `/drives/{id}/root/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/drives/{id}/root/unarchive` | beta | Delegated | Delegated |  | Invoke-MgBetaUnarchiveDriveRoot |
| GET | `/groups/{id}/drive` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgGroupDefaultDrive, Get-MgBetaGroupDefaultDrive |
| GET | `/groups/{id}/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/groups/{id}/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/groups/{id}/drive/items/{id}:/{id}:/content` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/groups/{id}/drive/items/{id}:/{id}:/contentStream` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}:/{id}:/createUploadSession` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/checkin` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/checkout` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/groups/{id}/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/contentStream` | beta | Delegated | Delegated |  |  |
| PUT | `/groups/{id}/drive/items/{id}/contentStream` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/copy` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/createLink` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/createuploadsession` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/discardCheckout` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/follow` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/invite` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/permissions/{id}/revokeGrants` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/preview` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/delta` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/search(q='{id}')` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/subscriptions/socketIo` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drives` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgGroupDrive, Get-MgBetaGroupDrive |
| POST | `/groups/{id}/events` | beta | Delegated | Delegated |  | New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaGroupExtension |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | beta | Delegated | Delegated |  | Invoke-MgBetaReplyGroupThreadPost |
| GET | `/me/drive` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/me/drive/following` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| DELETE | `/me/drive/following/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/me/drive/items/{id}:/{id}:/content` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/me/drive/items/{id}:/{id}:/contentStream` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}:/{id}:/createUploadSession` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/capabilities` | v1.0, beta | Delegated |  |  |  |
| POST | `/me/drive/items/{id}/checkin` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/checkout` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| PUT | `/me/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/contentStream` | beta | Delegated | Delegated |  |  |
| PUT | `/me/drive/items/{id}/contentStream` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/copy` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/createLink` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/createuploadsession` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/discardCheckout` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/extensions` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/extensions` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/extensions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/extensions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/extensions/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/follow` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/invite` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/officeActivities` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/officeActivities` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/permissions` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/permissions/{id}/revokeGrants` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/preview` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/unfollow` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/versions/{id}/restoreVersion` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/current` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/workbook/application` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/application/calculate` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/closeSession` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/comments` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/comments` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/comments/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/comments/{id}/replies` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/comments/{id}/replies` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/comments/{id}/replies/{id}` | v1.0 | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/comments/{id}/task` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/comments/{id}/task/changes` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/comments/{id}/task/changes/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/createSession` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/names/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}/range` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/boundingRect` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/cell` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/column` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/delete` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/entireColumn` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/entireRow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}/range/format` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/format/autofitColumns` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/format/autofitRows` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders(<sideIndex>)` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders(<sideIndex>)` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders/{id}` | v1.0 | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders/{id}` | v1.0 | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders/itemat` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format/borders/itemAt(index={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format/fill` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}/range/format/fill` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/format/fill/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}/range/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/format/protection` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/names/{id}/range/format/protection` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/insert` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/intersection` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/lastCell` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/lastColumn` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/lastRow` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/merge` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/offsetRange` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/row` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/sort/apply` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/{id}/range/unmerge` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/names/{id}/range/usedRange` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/names/add` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/operations/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/refreshSession` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tableRowOperationResult(key={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/tables/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/add` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/clearFilters` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/dataBodyRange` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/filter/apply` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/filter/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/headerRowRange` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/boundingRect` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/cell` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/column` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/delete` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/entireColumn` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/entireRow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/autofitColumns` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/autofitRows` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders(<sideIndex>)` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders(<sideIndex>)` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders/{id}` | v1.0 | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders/{id}` | v1.0 | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders/itemat` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/borders/itemAt(index={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/fill` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/fill` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/fill/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/protection` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/format/protection` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/insert` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/intersection` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/lastCell` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/lastColumn` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/lastRow` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/merge` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/offsetRange` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/row` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/sort/apply` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/unmerge` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/range/usedRange` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/{id}/totalRowRange` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/add` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/columns/itemat` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/columns/itemAt(index={id})` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/convertToRange` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/dataBodyRange` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/headerRowRange` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/range` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/reapplyFilters` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/rows` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/rows` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/rows/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/rows/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/tables/{id}/rows/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/rows/{id}/range` | beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/rows/add` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/rows/itemat` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/rows/itemAt(index={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/rows/itemAt(index={id})/range` | v1.0 | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/sort` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/sort/apply` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/sort/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/sort/fields/icon` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/tables/{id}/sort/fields/icon` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/{id}/sort/reapply` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables/{id}/totalRowRange` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/tables/add` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/worksheets` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/worksheets/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/cell(row={id},column={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis/format/line` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis/format/line` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis/format/line/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis/title` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/categoryAxis/title` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/format/line` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/format/line` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/format/line/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/majorGridlines` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/majorGridlines` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/majorgridlines/format/line` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/majorGridlines/format/line` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/majorGridlines/format/line/clear` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/title` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/seriesAxis/title` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/valueAxis` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/valueAxis` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/valueAxis/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/valueAxis/format/font` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/valueAxis/majorGridlines` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/valueAxis/majorGridlines` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/charts/{id}/axes/valueAxis/minorGridlines` | v1.0, beta | Delegated | Delegated |  |  |

1268 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [deleted](https://learn.microsoft.com/graph/api/resources/deleted?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [driveItemVersion](https://learn.microsoft.com/graph/api/resources/driveitemversion?view=graph-rest-1.0)
- [driveRecipient](https://learn.microsoft.com/graph/api/resources/driverecipient?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [File](https://learn.microsoft.com/graph/api/resources/file?view=graph-rest-1.0)
- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [itemActivity](https://learn.microsoft.com/graph/api/resources/itemactivity?view=graph-rest-1.0)
- [itemActivityStat](https://learn.microsoft.com/graph/api/resources/itemactivitystat?view=graph-rest-1.0)
- [itemAnalytics](https://learn.microsoft.com/graph/api/resources/itemanalytics?view=graph-rest-1.0)
- [itemReference](https://learn.microsoft.com/graph/api/resources/itemreference?view=graph-rest-1.0)
- [json](https://learn.microsoft.com/graph/api/resources/json?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [lockInfo](https://learn.microsoft.com/graph/api/resources/lockinfo?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [newsLinkPage](https://learn.microsoft.com/graph/api/resources/newslinkpage?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [recycleBin](https://learn.microsoft.com/graph/api/resources/recyclebin?view=graph-rest-1.0)
- [recycleBinItem](https://learn.microsoft.com/graph/api/resources/recyclebinitem?view=graph-rest-1.0)
- [remoteItem](https://learn.microsoft.com/graph/api/resources/remoteitem?view=graph-rest-1.0)
- [sharedDriveItem](https://learn.microsoft.com/graph/api/resources/shareddriveitem?view=graph-rest-1.0)
- [sharePointGroup](https://learn.microsoft.com/graph/api/resources/sharepointgroup?view=graph-rest-1.0)
- [sharingInvitation](https://learn.microsoft.com/graph/api/resources/sharinginvitation?view=graph-rest-1.0)
- [sharingLink](https://learn.microsoft.com/graph/api/resources/sharinglink?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [sitePage](https://learn.microsoft.com/graph/api/resources/sitepage?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [systemfacet](https://learn.microsoft.com/graph/api/resources/systemfacet?view=graph-rest-1.0)
- [Thumbnail](https://learn.microsoft.com/graph/api/resources/thumbnail?view=graph-rest-1.0)
- [ThumbnailSet](https://learn.microsoft.com/graph/api/resources/thumbnailset?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [uploadSession](https://learn.microsoft.com/graph/api/resources/uploadsession?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [workbookApplication](https://learn.microsoft.com/graph/api/resources/workbookapplication?view=graph-rest-1.0)
- [workbookChart](https://learn.microsoft.com/graph/api/resources/workbookchart?view=graph-rest-1.0)
- [workbookChartAxis](https://learn.microsoft.com/graph/api/resources/workbookchartaxis?view=graph-rest-1.0)
- [workbookChartAxisTitle](https://learn.microsoft.com/graph/api/resources/workbookchartaxistitle?view=graph-rest-1.0)
- [workbookChartDataLabels](https://learn.microsoft.com/graph/api/resources/workbookchartdatalabels?view=graph-rest-1.0)
- [workbookChartFont](https://learn.microsoft.com/graph/api/resources/workbookchartfont?view=graph-rest-1.0)
- [workbookChartGridlines](https://learn.microsoft.com/graph/api/resources/workbookchartgridlines?view=graph-rest-1.0)
- [workbookChartLegend](https://learn.microsoft.com/graph/api/resources/workbookchartlegend?view=graph-rest-1.0)
- [workbookChartLineFormat](https://learn.microsoft.com/graph/api/resources/workbookchartlineformat?view=graph-rest-1.0)
- [workbookChartPoint](https://learn.microsoft.com/graph/api/resources/workbookchartpoint?view=graph-rest-1.0)
- [workbookChartSeries](https://learn.microsoft.com/graph/api/resources/workbookchartseries?view=graph-rest-1.0)
- [workbookChartTitle](https://learn.microsoft.com/graph/api/resources/workbookcharttitle?view=graph-rest-1.0)
- [workbookComment](https://learn.microsoft.com/graph/api/resources/workbookcomment?view=graph-rest-1.0)
- [workbookCommentReply](https://learn.microsoft.com/graph/api/resources/workbookcommentreply?view=graph-rest-1.0)
- [workbookDocumentTask](https://learn.microsoft.com/graph/api/resources/workbookdocumenttask?view=graph-rest-1.0)
- [workbookDocumentTaskChange](https://learn.microsoft.com/graph/api/resources/workbookdocumenttaskchange?view=graph-rest-1.0)
- [workbookFormatProtection](https://learn.microsoft.com/graph/api/resources/workbookformatprotection?view=graph-rest-1.0)
- [workbookIcon](https://learn.microsoft.com/graph/api/resources/workbookicon?view=graph-rest-1.0)
- [workbookNamedItem](https://learn.microsoft.com/graph/api/resources/workbooknameditem?view=graph-rest-1.0)
- [workbookOperation](https://learn.microsoft.com/graph/api/resources/workbookoperation?view=graph-rest-1.0)
- [workbookPivotTable](https://learn.microsoft.com/graph/api/resources/workbookpivottable?view=graph-rest-1.0)
- [workbookRange](https://learn.microsoft.com/graph/api/resources/workbookrange?view=graph-rest-1.0)
- [workbookRangeBorder](https://learn.microsoft.com/graph/api/resources/workbookrangeborder?view=graph-rest-1.0)
- [workbookRangeFill](https://learn.microsoft.com/graph/api/resources/workbookrangefill?view=graph-rest-1.0)
- [workbookRangeFont](https://learn.microsoft.com/graph/api/resources/workbookrangefont?view=graph-rest-1.0)
- [workbookRangeFormat](https://learn.microsoft.com/graph/api/resources/workbookrangeformat?view=graph-rest-1.0)
- [workbookRangeView](https://learn.microsoft.com/graph/api/resources/workbookrangeview?view=graph-rest-1.0)
- [workbookSessionInfo](https://learn.microsoft.com/graph/api/resources/workbooksessioninfo?view=graph-rest-1.0)
- [workbookTable](https://learn.microsoft.com/graph/api/resources/workbooktable?view=graph-rest-1.0)
- [workbookTableColumn](https://learn.microsoft.com/graph/api/resources/workbooktablecolumn?view=graph-rest-1.0)
- [workbookTableRow](https://learn.microsoft.com/graph/api/resources/workbooktablerow?view=graph-rest-1.0)
- [workbookTableSort](https://learn.microsoft.com/graph/api/resources/workbooktablesort?view=graph-rest-1.0)
- [workbookWorksheet](https://learn.microsoft.com/graph/api/resources/workbookworksheet?view=graph-rest-1.0)
- [workbookWorksheetProtection](https://learn.microsoft.com/graph/api/resources/workbookworksheetprotection?view=graph-rest-1.0)
- [workbookWorksheetProtectionOptions](https://learn.microsoft.com/graph/api/resources/workbookworksheetprotectionoptions?view=graph-rest-1.0)
