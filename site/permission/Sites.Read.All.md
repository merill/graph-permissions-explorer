# Sites.Read.All

> Allows the application to read documents and list  items in all site collections on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/Sites.Read.All.html
Last changed: 2026-12-05 (36 APIs added)
Data checked: 2026-12-21

## Permission types

### Application

- Display name: Read items in all site collections 
- Description: Allows the app to read documents and list items in all site collections without a signed in user.
- ID: 332a536c-c7ef-4017-ab91-336970924f0d
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read items in all site collections
- Description: Allows the application to read documents and list  items in all site collections on behalf of the signed-in user
- ID: 205e70e5-aba6-4c52-a976-6d2d46c48043
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (375)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| POST | `/copilot/retrieval` | v1.0, beta | Delegated |  | Files.Read.All (Delegated) |  |
| POST | `/copilot/search` | beta | Delegated |  | Files.Read.All (Delegated) |  |
| GET | `/copilot/searchNextPage` | beta | Delegated |  | Files.Read.All (Delegated) |  |
| POST | `/copilot/sharepoint/grounding/fetchResources` | beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/devices/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDeviceExtension |
| GET | `/drive/items/{id}` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/drive/root:/{id}:/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drive/root:/{id}:/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drive/root/createdByUser/trendingAround` | beta | Delegated | Delegated |  |  |
| GET | `/drive/root/lastModifiedByUser/trendingAround` | beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}` | v1.0, beta | Application, Delegated |  | FileStorageContainer.Selected (Application), Files.Read (Delegated) | Get-MgDrive, Get-MgBetaDrive |
| GET | `/drives/{id}/activities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveActivity |
| POST | `/drives/{id}/cortexdrivebatch` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItem, Get-MgBetaDriveItem |
| GET | `/drives/{id}/items/{id}/activities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemActivity |
| GET | `/drives/{id}/items/{id}/analytics` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemAnalytic |
| GET | `/drives/{id}/items/{id}/analytics/allTime` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemAnalyticTime |
| GET | `/drives/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemAnalyticLastSevenDay |
| GET | `/drives/{id}/items/{id}/capabilities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/checkAccess` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemChild, Get-MgBetaDriveItemChild |
| GET | `/drives/{id}/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemContent, Get-MgBetaDriveItemContent |
| GET | `/drives/{id}/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemContentStream |
| GET | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| GET | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) | Invoke-MgExtractDriveItemSensitivityLabel, Invoke-MgBetaExtractDriveItemSensitivityLabel |
| POST | `/drives/{id}/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Invoke-MgFollowDriveItem, Invoke-MgBetaFollowDriveItem |
| GET | `/drives/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaDriveItemActivityByInterval |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/officeActivities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| GET | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Invoke-MgPreviewDriveItem, Invoke-MgBetaPreviewDriveItem |
| GET | `/drives/{id}/items/{id}/retentionLabel` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) | Get-MgDriveItemRetentionLabel, Get-MgBetaDriveItemRetentionLabel |
| GET | `/drives/{id}/items/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemThumbnail, Get-MgBetaDriveItemThumbnail |
| GET | `/drives/{id}/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveItemVersionContent, Get-MgBetaDriveItemVersionContent |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/querycortexitemsnippetsinbatch` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/drives/{id}/root:/{id}:/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/drives/{id}/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/drives/{id}/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgDriveRootDelta, Get-MgBetaDriveRootDelta |
| GET | `/drives/{id}/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Search-MgDriveRoot, Search-MgBetaDriveRoot |
| GET | `/groups/{id}/drive` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgGroupDefaultDrive, Get-MgBetaGroupDefaultDrive |
| GET | `/groups/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| POST | `/groups/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/drive/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/groups/{id}/drives` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgGroupDrive, Get-MgBetaGroupDrive |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaGroupExtension |
| GET | `/groups/{id}/sites/root` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension |
| GET | `/me/drive` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/me/drive/following` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| DELETE | `/me/drive/following/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/capabilities` | v1.0, beta | Delegated |  | Files.Read.All (Delegated) |  |
| GET | `/me/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| POST | `/me/drive/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/officeActivities` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/unfollow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/current` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/workbook/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/names` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/workbook/worksheets/{id}/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/recent` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/me/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/me/drive/root:/{id}:/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/root:/{id}:/workbook/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/root:/{id}:/workbook/worksheets/{id}/names` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/root:/{id}:/workbook/worksheets/{id}/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/me/drive/root/children` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/me/drive/sharedWithMe` | v1.0, beta | Delegated |  | Files.Read.All (Delegated) |  |
| GET | `/me/drive/special/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/special/{id}/children` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drives` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDrive, Get-MgBetaUserDrive |
| GET | `/me/followedSites` | v1.0, beta | Delegated | Delegated |  | Get-MgUserFollowedSite, Get-MgBetaUserFollowedSite |
| GET | `/me/homesite` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/insights/shared` | v1.0, beta | Delegated | Delegated |  | Get-MgUserInsightShared, Get-MgBetaUserInsightShared |
| GET | `/me/insights/trending` | v1.0, beta | Delegated | Delegated |  | Get-MgUserInsightTrending, Get-MgBetaUserInsightTrending |
| GET | `/me/insights/trending/{id}/resource` | v1.0, beta | Delegated | Delegated |  | Get-MgUserInsightTrendingResource, Get-MgBetaUserInsightTrendingResource |
| GET | `/me/insights/used` | v1.0, beta | Delegated | Delegated |  | Get-MgUserInsightUsed, Get-MgBetaUserInsightUsed |
| GET | `/me/insights/used/{id}/resource` | v1.0, beta | Delegated | Delegated |  | Get-MgUserInsightUsedResource, Get-MgBetaUserInsightUsedResource |
| GET | `/me/trendingAround` | beta | Delegated | Delegated |  |  |
| GET | `/organization/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaOrganizationExtension |
| POST | `/search/grounding` | beta | Delegated |  | Files.Read.All (Delegated) |  |
| POST | `/search/query` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Mail.Read (Delegated) | Invoke-MgQuerySearch, Invoke-MgBetaQuerySearch |
| GET | `/shares/{id}/driveItem/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgShareDriveItemContent, Get-MgBetaShareDriveItemContent |
| GET | `/shares/{id}/driveItem/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaShareDriveItemContentStream |
| POST | `/shares/{id}/driveItem/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites` | v1.0, beta | Application | Application |  | Get-MgSite, Get-MgBetaSite |
| GET | `/sites?search={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSite, Get-MgBetaSite |
| GET | `/sites/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSite, Get-MgBetaSite |
| GET | `/sites/{id}:/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/analytics` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteAnalytic |
| GET | `/sites/{id}/analytics/allTime` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteAnalyticTime |
| GET | `/sites/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteAnalyticLastSevenDay |
| GET | `/sites/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteColumn, Get-MgBetaSiteColumn |
| GET | `/sites/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteColumn, Get-MgBetaSiteColumn |
| GET | `/sites/{id}/contentModels/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/contentModels/{id}/getAppliedDrives` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/contentModels/getByName` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/contentTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentType, Get-MgBetaSiteContentType |
| GET | `/sites/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentType, Get-MgBetaSiteContentType |
| GET | `/sites/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentTypeColumn, Get-MgBetaSiteContentTypeColumn |
| GET | `/sites/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteContentTypeColumn, Get-MgBetaSiteContentTypeColumn |
| GET | `/sites/{id}/documentProcessingJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/drive` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteDefaultDrive, Get-MgBetaSiteDefaultDrive |
| GET | `/sites/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/capabilities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| POST | `/sites/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/officeActivities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/drive/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/drives` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteDrive, Get-MgBetaSiteDrive |
| GET | `/sites/{id}/extensions` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteActivityByInterval |
| GET | `/sites/{id}/getApplicableContentTypesForList` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/items/{id}/versions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/lists` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteList, Get-MgBetaSiteList |
| GET | `/sites/{id}/lists/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteList, Get-MgBetaSiteList |
| GET | `/sites/{id}/lists/{id}?expand=columns,items(expand=fields)` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteList, Get-MgBetaSiteList |
| GET | `/sites/{id}/lists/{id}/activities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteListActivity |
| GET | `/sites/{id}/lists/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListColumn, Get-MgBetaSiteListColumn |
| GET | `/sites/{id}/lists/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListColumn, Get-MgBetaSiteListColumn |
| GET | `/sites/{id}/lists/{id}/contentTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentType, Get-MgBetaSiteListContentType |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentType, Get-MgBetaSiteListContentType |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentTypeColumn, Get-MgBetaSiteListContentTypeColumn |
| GET | `/sites/{id}/lists/{id}/contentTypes/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListContentTypeColumn, Get-MgBetaSiteListContentTypeColumn |
| GET | `/sites/{id}/lists/{id}/items` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItem, Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items?expand=fields` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItem, Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items?expand=fields(select=Column1,Column2)` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItem, Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItem, Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items/{id}?expand=fields` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items/{id}?expand=fields(select=Column1,Column2)` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSiteListItem |
| GET | `/sites/{id}/lists/{id}/items/{id}/activities` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteListItemActivity |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteListItemAnalytic |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics/allTime` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItemDocumentSetVersion, Get-MgBetaSiteListItemDocumentSetVersion |
| GET | `/sites/{id}/lists/{id}/items/{id}/documentSetVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItemDocumentSetVersion, Get-MgBetaSiteListItemDocumentSetVersion |
| GET | `/sites/{id}/lists/{id}/items/{id}/driveItem` | v1.0 | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgSiteListItemDriveItem |
| GET | `/sites/{id}/lists/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgBetaSiteListItemActivityByInterval |
| GET | `/sites/{id}/lists/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItemPermission, Get-MgBetaSiteListItemPermission |
| GET | `/sites/{id}/lists/{id}/items/{id}/permissions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSiteListItemPermission |
| GET | `/sites/{id}/lists/{id}/items/{id}/versions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItemVersion, Get-MgBetaSiteListItemVersion |
| GET | `/sites/{id}/lists/{id}/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItemVersion, Get-MgBetaSiteListItemVersion |
| GET | `/sites/{id}/lists/{id}/items/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListItemDelta, Get-MgBetaSiteListItemDelta |
| GET | `/sites/{id}/lists/{id}/operations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListOperation, Get-MgBetaSiteListOperation |
| GET | `/sites/{id}/lists/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListOperation, Get-MgBetaSiteListOperation |
| GET | `/sites/{id}/lists/{id}/permissions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListPermission, Get-MgBetaSiteListPermission |
| GET | `/sites/{id}/lists/{id}/permissions/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSiteListPermission |
| GET | `/sites/{id}/lists/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteListPermission, Get-MgBetaSiteListPermission |
| GET | `/sites/{id}/migration/migrationJobs/{id}/progressEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/operations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteOperation, Get-MgBetaSiteOperation |
| GET | `/sites/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSiteOperation, Get-MgBetaSiteOperation |
| GET | `/sites/{id}/pages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePage, Get-MgBetaSitePage |
| GET | `/sites/{id}/pages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePage, Get-MgBetaSitePage |
| GET | `/sites/{id}/pages/{id}/canvaslayout/horizontalsections` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/horizontalsections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/horizontalsections/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/horizontalsections/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/horizontalsections/{id}/columns/{id}/webparts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/horizontalsections/{id}/columns/{id}/webparts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/horizontalsections/{id}/columns/{id}/webparts/{id}/getpositionofwebpart` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/verticalsection` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/verticalsection/webparts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/verticalsection/webparts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/canvaslayout/verticalsection/webparts/{id}/getpositionofwebpart` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/getwebpartsbyposition(horizontalsectionid={id},columnid={id},webpartindex={id},isinverticalsection={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.newsLinkPage` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePage, Get-MgBetaSitePageAsSitePage |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutHorizontalSection, Get-MgBetaSitePageAsSitePageCanvaLayoutHorizontalSection |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutHorizontalSection, Get-MgBetaSitePageAsSitePageCanvaLayoutHorizontalSection |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutHorizontalSectionColumn, Get-MgBetaSitePageAsSitePageCanvaLayoutHorizontalSectionColumn |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutHorizontalSectionColumn, Get-MgBetaSitePageAsSitePageCanvaLayoutHorizontalSectionColumn |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections/{id}/columns/{id}/webparts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutHorizontalSectionColumnWebpart, Get-MgBetaSitePageAsSitePageCanvaLayoutHorizontalSectionColumnWebpart |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections/{id}/columns/{id}/webparts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutHorizontalSectionColumnWebpart, Get-MgBetaSitePageAsSitePageCanvaLayoutHorizontalSectionColumnWebpart |
| DELETE | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections/{id}/columns/{id}/webparts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSitePageAsSitePageCanvaLayoutHorizontalSectionColumnWebpart, Remove-MgBetaSitePageAsSitePageCanvaLayoutHorizontalSectionColumnWebpart |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/horizontalSections/{id}/columns/{id}/webparts/{id}/getPositionOfWebPart` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/verticalSection` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutVerticalSection, Get-MgBetaSitePageAsSitePageCanvaLayoutVerticalSection |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/verticalSection/webparts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutVerticalSectionWebpart, Get-MgBetaSitePageAsSitePageCanvaLayoutVerticalSectionWebpart |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/verticalSection/webparts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageCanvaLayoutVerticalSectionWebpart, Get-MgBetaSitePageAsSitePageCanvaLayoutVerticalSectionWebpart |
| DELETE | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/verticalSection/webparts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSitePageAsSitePageCanvaLayoutVerticalSectionWebpart, Remove-MgBetaSitePageAsSitePageCanvaLayoutVerticalSectionWebpart |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/canvasLayout/verticalSection/webparts/{id}/getPositionOfWebPart` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitepage/getWebPartsByPosition` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/webparts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageWebPart, Get-MgBetaSitePageAsSitePageWebPart |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/webParts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePageWebPart, Get-MgBetaSitePageAsSitePageWebPart |
| DELETE | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/webParts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSitePageAsSitePageWebPart, Remove-MgBetaSitePageAsSitePageWebPart |
| GET | `/sites/{id}/pages/{id}/microsoft.graph.sitePage/webParts/{id}/getPositionOfWebPart` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/webparts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/webparts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/{id}/webparts/{id}/getpositionofwebpart` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/microsoft.graph.newsLinkPage` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pages/microsoft.graph.sitePage` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSitePageAsSitePage, Get-MgBetaSitePageAsSitePage |
| GET | `/sites/{id}/pageTemplates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pageTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pageTemplates/{id}/microsoft.graph.pageTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/pageTemplates/microsoft.graph.pageTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/recycleBin/items` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/sites/{id}/searchCustomIndex(q={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/settings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/sites` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSubSite, Get-MgBetaSubSite |
| GET | `/sites/contoso.sharepoint.com` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/delta` | v1.0, beta | Application | Application |  | Get-MgSiteDelta, Get-MgBetaSiteDelta |
| GET | `/sites/getAllSites` | v1.0, beta | Application | Application |  | Get-MgAllSite, Get-MgBetaAllSite |
| GET | `/sites/root` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/subscriptions` | v1.0 | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0 | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey |
| GET | `/teams/{id}/channels/{id}/filesFolder` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgTeamChannelFileFolder, Get-MgBetaTeamChannelFileFolder |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserContactExtension |
| GET | `/users/{id}/drive` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/users/{id}/drive/following` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| DELETE | `/users/{id}/drive/following/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| POST | `/users/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails/{id}/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails/{id}/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/unfollow` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/current` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/workbook/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/workbook/worksheets/{id}/names` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/workbook/worksheets/{id}/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/users/{id}/drive/recent` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/contentStream` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/users/{id}/drive/root:/{id}:/permissions` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/root:/{id}:/workbook/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/workbook/worksheets/{id}/names` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/users/{id}/drive/root:/{id}:/workbook/worksheets/{id}/names/add` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/users/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/users/{id}/drive/root/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root/delta` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/sharedwithme` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application) |  |
| GET | `/users/{id}/drive/special/{id}` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/special/{id}/children` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) |  |
| GET | `/users/{id}/drives` | v1.0, beta | Application, Delegated |  | Files.Read.All (Application), Files.Read (Delegated) | Get-MgUserDrive, Get-MgBetaUserDrive |
| GET | `/users/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserExtension |
| GET | `/users/{id}/followedsites` | v1.0, beta | Delegated | Delegated |  | Get-MgUserFollowedSite, Get-MgBetaUserFollowedSite |
| GET | `/users/{id}/homesite` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/insights/shared` | v1.0, beta | Delegated | Delegated |  | Get-MgUserInsightShared, Get-MgBetaUserInsightShared |
| GET | `/users/{id}/insights/trending` | v1.0, beta | Delegated | Delegated |  | Get-MgUserInsightTrending, Get-MgBetaUserInsightTrending |
| GET | `/users/{id}/insights/trending/{id}/resource` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserInsightTrendingResource, Get-MgBetaUserInsightTrendingResource |
| GET | `/users/{id}/insights/used` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserInsightUsed, Get-MgBetaUserInsightUsed |
| GET | `/users/{id}/insights/used/{id}/resource` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserInsightUsedResource, Get-MgBetaUserInsightUsedResource |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserTodoTaskExtension |
| GET | `/users/{id}/trendingAround` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [baseSitePage](https://learn.microsoft.com/graph/api/resources/basesitepage?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contentModel](https://learn.microsoft.com/graph/api/resources/contentmodel?view=graph-rest-1.0)
- [contentModelUsage](https://learn.microsoft.com/graph/api/resources/contentmodelusage?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [deleted](https://learn.microsoft.com/graph/api/resources/deleted?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [documentSetVersion](https://learn.microsoft.com/graph/api/resources/documentsetversion?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [driveItemVersion](https://learn.microsoft.com/graph/api/resources/driveitemversion?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extractSensitivityLabelsResult](https://learn.microsoft.com/graph/api/resources/extractsensitivitylabelsresult?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [horizontalSection](https://learn.microsoft.com/graph/api/resources/horizontalsection?view=graph-rest-1.0)
- [horizontalSectionColumn](https://learn.microsoft.com/graph/api/resources/horizontalsectioncolumn?view=graph-rest-1.0)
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
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [newsLinkPage](https://learn.microsoft.com/graph/api/resources/newslinkpage?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [pageTemplate](https://learn.microsoft.com/graph/api/resources/pagetemplate?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [recycleBin](https://learn.microsoft.com/graph/api/resources/recyclebin?view=graph-rest-1.0)
- [recycleBinItem](https://learn.microsoft.com/graph/api/resources/recyclebinitem?view=graph-rest-1.0)
- [remoteItem](https://learn.microsoft.com/graph/api/resources/remoteitem?view=graph-rest-1.0)
- [richLongRunningOperation](https://learn.microsoft.com/graph/api/resources/richlongrunningoperation?view=graph-rest-1.0)
- [search-api-overview](https://learn.microsoft.com/graph/api/resources/search-api-overview?view=graph-rest-1.0)
- [searchHit](https://learn.microsoft.com/graph/api/resources/searchhit?view=graph-rest-1.0)
- [searchRequest](https://learn.microsoft.com/graph/api/resources/searchrequest?view=graph-rest-1.0)
- [searchResponse](https://learn.microsoft.com/graph/api/resources/searchresponse?view=graph-rest-1.0)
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
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [verticalSection](https://learn.microsoft.com/graph/api/resources/verticalsection?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
- [webPart](https://learn.microsoft.com/graph/api/resources/webpart?view=graph-rest-1.0)
- [webPartPosition](https://learn.microsoft.com/graph/api/resources/webpartposition?view=graph-rest-1.0)
- [workbookNamedItem](https://learn.microsoft.com/graph/api/resources/workbooknameditem?view=graph-rest-1.0)
