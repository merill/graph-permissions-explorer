# Files.Read.All

> Allows the app to read all files the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/Files.Read.All.html
Last changed: 2026-12-05 (22 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read files in all site collections
- Description: Allows the app to read all files in all site collections without a signed in user.
- ID: 01d4889c-1287-42c6-ac1f-5d1e02578ef6
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read all files that user can access
- Description: Allows the app to read all files the signed-in user can access.
- ID: df85f4d6-205c-4ac5-a5ea-6bf408dba283
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (235)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/copilot/retrieval` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/copilot/search` | beta | Delegated | Delegated |  |  |
| GET | `/copilot/searchNextPage` | beta | Delegated | Delegated |  |  |
| POST | `/copilot/sharepoint/grounding/fetchResources` | beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drive/items/{id}` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drive/items/{id}/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drive/root:/{id}:/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drive/root:/{id}:/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDrive, Get-MgBetaDrive |
| GET | `/drives/{id}/activities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaDriveActivity |
| POST | `/drives/{id}/cortexdrivebatch` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItem, Get-MgBetaDriveItem |
| GET | `/drives/{id}/items/{id}/activities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaDriveItemActivity |
| GET | `/drives/{id}/items/{id}/analytics` | beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaDriveItemAnalytic |
| GET | `/drives/{id}/items/{id}/analytics/allTime` | v1.0 | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemAnalyticTime |
| GET | `/drives/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemAnalyticLastSevenDay |
| GET | `/drives/{id}/items/{id}/capabilities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/drives/{id}/items/{id}/checkAccess` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemChild, Get-MgBetaDriveItemChild |
| GET | `/drives/{id}/items/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemContent, Get-MgBetaDriveItemContent |
| GET | `/drives/{id}/items/{id}/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaDriveItemContentStream |
| GET | `/drives/{id}/items/{id}/extensions` | beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| GET | `/drives/{id}/items/{id}/extensions/{id}` | beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgExtractDriveItemSensitivityLabel, Invoke-MgBetaExtractDriveItemSensitivityLabel |
| POST | `/drives/{id}/items/{id}/follow` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Invoke-MgFollowDriveItem, Invoke-MgBetaFollowDriveItem |
| GET | `/drives/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaDriveItemActivityByInterval |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/officeActivities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| GET | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/preview` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Invoke-MgPreviewDriveItem, Invoke-MgBetaPreviewDriveItem |
| GET | `/drives/{id}/items/{id}/retentionLabel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDriveItemRetentionLabel, Get-MgBetaDriveItemRetentionLabel |
| PATCH | `/drives/{id}/items/{id}/retentionLabel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDriveItemRetentionLabel, Update-MgBetaDriveItemRetentionLabel |
| GET | `/drives/{id}/items/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/thumbnails` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemThumbnail, Get-MgBetaDriveItemThumbnail |
| GET | `/drives/{id}/items/{id}/versions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveItemVersionContent, Get-MgBetaDriveItemVersionContent |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/drives/{id}/querycortexitemsnippetsinbatch` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/drives/{id}/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/drives/{id}/root:/{id}:/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/drives/{id}/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/drives/{id}/root/delta` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgDriveRootDelta, Get-MgBetaDriveRootDelta |
| GET | `/drives/{id}/root/search(q='{id}')` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Search-MgDriveRoot, Search-MgBetaDriveRoot |
| GET | `/groups/{id}/drive` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgGroupDefaultDrive, Get-MgBetaGroupDefaultDrive |
| GET | `/groups/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root` | v1.0, beta | Application | Application |  |  |
| GET | `/groups/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/groups/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/groups/{id}/drive/root/delta` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/groups/{id}/drive/root/weburl` | v1.0, beta | Application | Application |  |  |
| GET | `/groups/{id}/drives` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgGroupDrive, Get-MgBetaGroupDrive |
| GET | `/me/drive` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/me/drive/following` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| DELETE | `/me/drive/following/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/capabilities` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/extensions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/drive/items/{id}/follow` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/officeActivities` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/preview` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/items/{id}/unfollow` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/current` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/items/{id}/versions/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/recent` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/content?format={id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/me/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/drive/root:/{id}:/permissions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/streams` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/streams/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| POST | `/me/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/me/drive/root/children` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/root/delta` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/me/drive/sharedWithMe` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/special/{id}` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drive/special/{id}/children` | v1.0, beta | Delegated |  | Files.Read (Delegated) |  |
| GET | `/me/drives` | v1.0, beta | Delegated |  | Files.Read (Delegated) | Get-MgUserDrive, Get-MgBetaUserDrive |
| POST | `/search/grounding` | beta | Delegated | Delegated |  |  |
| POST | `/search/query` | v1.0, beta | Application, Delegated | Application | Mail.Read (Delegated) | Invoke-MgQuerySearch, Invoke-MgBetaQuerySearch |
| GET | `/shares/{id}/driveItem/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgShareDriveItemContent, Get-MgBetaShareDriveItemContent |
| GET | `/shares/{id}/driveItem/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaShareDriveItemContentStream |
| POST | `/shares/{id}/driveItem/preview` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/analytics` | beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaSiteAnalytic |
| GET | `/sites/{id}/analytics/allTime` | v1.0 | Application, Delegated | Application | Files.Read (Delegated) | Get-MgSiteAnalyticTime |
| GET | `/sites/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated | Application | Files.Read (Delegated) | Get-MgSiteAnalyticLastSevenDay |
| GET | `/sites/{id}/drive` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgSiteDefaultDrive, Get-MgBetaSiteDefaultDrive |
| GET | `/sites/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/capabilities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/sites/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/officeActivities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/sites/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| GET | `/sites/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/sites/{id}/drive/root/delta` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/drives` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgSiteDrive, Get-MgBetaSiteDrive |
| GET | `/sites/{id}/extensions` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Application | Mail.Read (Delegated) |  |
| GET | `/sites/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaSiteActivityByInterval |
| GET | `/sites/{id}/lists/{id}/activities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaSiteListActivity |
| GET | `/sites/{id}/lists/{id}/items/{id}/activities` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaSiteListItemActivity |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics` | beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaSiteListItemAnalytic |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics/allTime` | v1.0 | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/driveItem` | v1.0 | Application, Delegated | Application | Files.Read (Delegated) | Get-MgSiteListItemDriveItem |
| GET | `/sites/{id}/lists/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgBetaSiteListItemActivityByInterval |
| GET | `/sites/{id}/recycleBin/items` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/subscriptions` | v1.0 | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription |
| GET | `/teams/{id}/channels/{id}/filesFolder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamChannelFileFolder, Get-MgBetaTeamChannelFileFolder |
| GET | `/users/{id}/drive` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/users/{id}/drive/following` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| DELETE | `/users/{id}/drive/following/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/contentStream` | beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/drive/items/{id}/follow` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/preview` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails/{id}/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails/{id}/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/items/{id}/unfollow` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/items/{id}/versions/current` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/recent` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/contentStream` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/root:/{id}:/extractSensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/permissions` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/streams` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| POST | `/users/{id}/drive/root:/{id}/extractsensitivitylabels` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.All (Application) |  |
| GET | `/users/{id}/drive/root/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root/delta` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/root/search(q='{id}')` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/sharedwithme` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/drive/special/{id}` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drive/special/{id}/children` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) |  |
| GET | `/users/{id}/drives` | v1.0, beta | Application, Delegated | Application | Files.Read (Delegated) | Get-MgUserDrive, Get-MgBetaUserDrive |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [deleted](https://learn.microsoft.com/graph/api/resources/deleted?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [driveItemVersion](https://learn.microsoft.com/graph/api/resources/driveitemversion?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extractSensitivityLabelsResult](https://learn.microsoft.com/graph/api/resources/extractsensitivitylabelsresult?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [itemActivity](https://learn.microsoft.com/graph/api/resources/itemactivity?view=graph-rest-1.0)
- [itemActivityStat](https://learn.microsoft.com/graph/api/resources/itemactivitystat?view=graph-rest-1.0)
- [itemAnalytics](https://learn.microsoft.com/graph/api/resources/itemanalytics?view=graph-rest-1.0)
- [itemReference](https://learn.microsoft.com/graph/api/resources/itemreference?view=graph-rest-1.0)
- [itemRetentionLabel](https://learn.microsoft.com/graph/api/resources/itemretentionlabel?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [recycleBin](https://learn.microsoft.com/graph/api/resources/recyclebin?view=graph-rest-1.0)
- [recycleBinItem](https://learn.microsoft.com/graph/api/resources/recyclebinitem?view=graph-rest-1.0)
- [remoteItem](https://learn.microsoft.com/graph/api/resources/remoteitem?view=graph-rest-1.0)
- [search-api-overview](https://learn.microsoft.com/graph/api/resources/search-api-overview?view=graph-rest-1.0)
- [searchHit](https://learn.microsoft.com/graph/api/resources/searchhit?view=graph-rest-1.0)
- [searchRequest](https://learn.microsoft.com/graph/api/resources/searchrequest?view=graph-rest-1.0)
- [searchResponse](https://learn.microsoft.com/graph/api/resources/searchresponse?view=graph-rest-1.0)
- [sharingInvitation](https://learn.microsoft.com/graph/api/resources/sharinginvitation?view=graph-rest-1.0)
- [sharingLink](https://learn.microsoft.com/graph/api/resources/sharinglink?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [systemfacet](https://learn.microsoft.com/graph/api/resources/systemfacet?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [Thumbnail](https://learn.microsoft.com/graph/api/resources/thumbnail?view=graph-rest-1.0)
- [ThumbnailSet](https://learn.microsoft.com/graph/api/resources/thumbnailset?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
