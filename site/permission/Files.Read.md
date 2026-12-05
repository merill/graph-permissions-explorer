# Files.Read

> Allows the app to read the signed-in user's files.

Source: https://graphpermissions.merill.net/permission/Files.Read.html
Last changed: 2026-12-05 (28 APIs added)
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read user files
- Description: Allows the app to read the signed-in user's files.
- ID: 10465720-29dd-4523-a11a-6a75c743c9d9
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

For personal accounts, *Files.Read* also grant access to files shared with the signed-in user.

## APIs (235)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaAdministrativeUnitExtension |
| POST | `/copilot/sharepoint/grounding/fetchResources` | beta | Delegated | Delegated |  |  |
| GET | `/devices/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDeviceExtension |
| GET | `/drive/items/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/contentStream` | beta | Delegated | Delegated |  |  |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/drive/root:/{id}:/content?format={id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drive/root:/{id}:/contentStream` | beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgDrive, Get-MgBetaDrive |
| GET | `/drives/{id}/activities` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaDriveActivity |
| POST | `/drives/{id}/cortexdrivebatch` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItem, Get-MgBetaDriveItem |
| GET | `/drives/{id}/items/{id}/activities` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaDriveItemActivity |
| GET | `/drives/{id}/items/{id}/analytics` | beta | Delegated | Delegated |  | Get-MgBetaDriveItemAnalytic |
| GET | `/drives/{id}/items/{id}/analytics/allTime` | v1.0 | Delegated | Delegated |  | Get-MgDriveItemAnalyticTime |
| GET | `/drives/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Delegated | Delegated |  | Get-MgDriveItemAnalyticLastSevenDay |
| GET | `/drives/{id}/items/{id}/capabilities` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/items/{id}/checkAccess` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/children` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemChild, Get-MgBetaDriveItemChild |
| GET | `/drives/{id}/items/{id}/content` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemContent, Get-MgBetaDriveItemContent |
| GET | `/drives/{id}/items/{id}/contentStream` | beta | Delegated | Delegated |  | Get-MgBetaDriveItemContentStream |
| GET | `/drives/{id}/items/{id}/extensions` | beta | Delegated | Delegated |  | Get-MgBetaDriveItemExtension |
| GET | `/drives/{id}/items/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDriveItemExtension |
| POST | `/drives/{id}/items/{id}/follow` | v1.0, beta | Delegated | Delegated |  | Invoke-MgFollowDriveItem, Invoke-MgBetaFollowDriveItem |
| GET | `/drives/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaDriveItemActivityByInterval |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/media/previewThumbnailsQualitySets/{id}/sprites/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/officeActivities` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| GET | `/drives/{id}/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemPermission, Get-MgBetaDriveItemPermission |
| POST | `/drives/{id}/items/{id}/preview` | v1.0, beta | Delegated | Delegated |  | Invoke-MgPreviewDriveItem, Invoke-MgBetaPreviewDriveItem |
| GET | `/drives/{id}/items/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/thumbnails` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemThumbnail, Get-MgBetaDriveItemThumbnail |
| GET | `/drives/{id}/items/{id}/versions` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemVersion, Get-MgBetaDriveItemVersion |
| GET | `/drives/{id}/items/{id}/versions/{id}/content` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveItemVersionContent, Get-MgBetaDriveItemVersionContent |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/list/subscriptions/socketIo` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/querycortexitemsnippetsinbatch` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/root:/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/root:/{id}:/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/root:/{id}:/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/root/delta` | v1.0, beta | Delegated | Delegated |  | Get-MgDriveRootDelta, Get-MgBetaDriveRootDelta |
| GET | `/drives/{id}/root/search(q='{id}')` | v1.0, beta | Delegated | Delegated |  | Search-MgDriveRoot, Search-MgBetaDriveRoot |
| GET | `/drives/{id}/root/subscriptions/socketIo` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupDefaultDrive, Get-MgBetaGroupDefaultDrive |
| GET | `/groups/{id}/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/contentStream` | beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/follow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/preview` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/versions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root:/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root/search(q='{id}')` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root/subscriptions/socketIo` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root/weburl` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drives` | v1.0, beta | Delegated | Delegated |  | Get-MgGroupDrive, Get-MgBetaGroupDrive |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaGroupExtension |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaGroupThreadPostExtension |
| GET | `/me/drive` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/me/drive/following` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/following/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/content?format={id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/contentStream` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/extensions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/extensions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/follow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/preview` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/thumbnails` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/thumbnails/{id}/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/unfollow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/versions/current` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/tables` | v1.0 | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/workbook/worksheets/{id}/names` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/recent` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/content?format={id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/contentStream` | beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/workbook/tables` | v1.0 | Delegated | Delegated |  |  |
| GET | `/me/drive/root:/{id}:/workbook/worksheets/{id}/names` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| GET | `/me/drive/root/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root/search(q='{id}')` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/root/subscriptions/socketIo` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/special/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/special/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drives` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDrive, Get-MgBetaUserDrive |
| GET | `/organization/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaOrganizationExtension |
| GET | `/shares/{id}/driveItem/content` | v1.0, beta | Delegated | Delegated |  | Get-MgShareDriveItemContent, Get-MgBetaShareDriveItemContent |
| GET | `/shares/{id}/driveItem/contentStream` | beta | Delegated | Delegated |  | Get-MgBetaShareDriveItemContentStream |
| POST | `/shares/{id}/driveItem/preview` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/analytics` | beta | Delegated | Delegated |  | Get-MgBetaSiteAnalytic |
| GET | `/sites/{id}/analytics/allTime` | v1.0 | Delegated | Delegated |  | Get-MgSiteAnalyticTime |
| GET | `/sites/{id}/analytics/lastSevenDays` | v1.0 | Delegated | Delegated |  | Get-MgSiteAnalyticLastSevenDay |
| GET | `/sites/{id}/drive` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteDefaultDrive, Get-MgBetaSiteDefaultDrive |
| GET | `/sites/{id}/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/capabilities` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/contentStream` | beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/items/{id}/follow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/officeActivities` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/items/{id}/preview` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/versions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/root:/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/root/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/root/search(q='{id}')` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drives` | v1.0, beta | Delegated | Delegated |  | Get-MgSiteDrive, Get-MgBetaSiteDrive |
| GET | `/sites/{id}/extensions` | beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaSiteActivityByInterval |
| GET | `/sites/{id}/lists/{id}/activities` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaSiteListActivity |
| GET | `/sites/{id}/lists/{id}/drive/root/subscriptions/socketIo` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/activities` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaSiteListItemActivity |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics` | beta | Delegated | Delegated |  | Get-MgBetaSiteListItemAnalytic |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics/allTime` | v1.0 | Delegated | Delegated |  |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/analytics/lastSevenDays` | v1.0 | Delegated | Delegated |  |  |
| GET | `/sites/{id}/lists/{id}/items/{id}/driveItem` | v1.0 | Delegated | Delegated |  | Get-MgSiteListItemDriveItem |
| GET | `/sites/{id}/lists/{id}/items/{id}/getActivitiesByInterval(startDateTime={id},endDateTime={id},interval={id})` | v1.0, beta | Delegated | Delegated |  | Get-MgBetaSiteListItemActivityByInterval |
| GET | `/sites/{id}/recycleBin/items` | beta | Delegated | Delegated |  |  |
| GET | `/teams/{id}/channels/{id}/filesFolder` | v1.0, beta | Delegated | Delegated |  | Get-MgTeamChannelFileFolder, Get-MgBetaTeamChannelFileFolder |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserContactExtension |
| GET | `/users/{id}/drive` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDefaultDrive, Get-MgBetaUserDefaultDrive |
| GET | `/users/{id}/drive/following` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/following/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/contentStream` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/items/{id}/follow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/permissions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/items/{id}/preview` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails/{id}/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/thumbnails/{id}/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/items/{id}/unfollow` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/versions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/versions/{id}/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/versions/current` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/workbook/tables` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/workbook/worksheets/{id}/names` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| GET | `/users/{id}/drive/recent` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/contentStream` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/permissions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/streams` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/streams/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/streams/{id}/content` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/workbook/tables` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}:/workbook/worksheets/{id}/names` | v1.0, beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| GET | `/users/{id}/drive/root/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root/delta` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root/search(q='{id}')` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root/subscriptions/socketio` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/special/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/special/{id}/children` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drives` | v1.0, beta | Delegated | Delegated |  | Get-MgUserDrive, Get-MgBetaUserDrive |
| GET | `/users/{id}/events/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserExtension |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserTodoTaskExtension |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [deleted](https://learn.microsoft.com/graph/api/resources/deleted?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [driveItemVersion](https://learn.microsoft.com/graph/api/resources/driveitemversion?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [itemActivity](https://learn.microsoft.com/graph/api/resources/itemactivity?view=graph-rest-1.0)
- [itemActivityStat](https://learn.microsoft.com/graph/api/resources/itemactivitystat?view=graph-rest-1.0)
- [itemAnalytics](https://learn.microsoft.com/graph/api/resources/itemanalytics?view=graph-rest-1.0)
- [itemReference](https://learn.microsoft.com/graph/api/resources/itemreference?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [recycleBin](https://learn.microsoft.com/graph/api/resources/recyclebin?view=graph-rest-1.0)
- [recycleBinItem](https://learn.microsoft.com/graph/api/resources/recyclebinitem?view=graph-rest-1.0)
- [remoteItem](https://learn.microsoft.com/graph/api/resources/remoteitem?view=graph-rest-1.0)
- [sharingInvitation](https://learn.microsoft.com/graph/api/resources/sharinginvitation?view=graph-rest-1.0)
- [sharingLink](https://learn.microsoft.com/graph/api/resources/sharinglink?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [systemfacet](https://learn.microsoft.com/graph/api/resources/systemfacet?view=graph-rest-1.0)
- [Thumbnail](https://learn.microsoft.com/graph/api/resources/thumbnail?view=graph-rest-1.0)
- [ThumbnailSet](https://learn.microsoft.com/graph/api/resources/thumbnailset?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [workbookNamedItem](https://learn.microsoft.com/graph/api/resources/workbooknameditem?view=graph-rest-1.0)
- [workbookTable](https://learn.microsoft.com/graph/api/resources/workbooktable?view=graph-rest-1.0)
