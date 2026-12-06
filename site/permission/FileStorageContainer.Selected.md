# FileStorageContainer.Selected

> Allows the application to utilize the file storage container platform to manage containers on behalf of the signed in user. The specific file storage containers and the permissions granted to them will be configured in Microsoft 365 by the developer of each container type.

Source: https://graphpermissions.merill.net/permission/FileStorageContainer.Selected.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Access selected file storage containers
- Description: Allows the application to utilize the file storage container platform to manage containers, without a signed-in user. The specific file storage containers and the permissions granted to them will be configured in Microsoft 365 by the developer of each container type.
- ID: 40dc41bc-0f7e-42ff-89bd-d9516947e474
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Access selected file storage containers
- Description: Allows the application to utilize the file storage container platform to manage containers on behalf of the signed in user. The specific file storage containers and the permissions granted to them will be configured in Microsoft 365 by the developer of each container type.
- ID: 085ca537-6565-41c2-aca7-db852babc212
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (67)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/copilot/retrieval` | v1.0, beta | Delegated |  |  |  |
| GET | `/drives/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDrive, Get-MgBetaDrive |
| POST | `/storage/fileStorage/containers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers?$filter=containerTypeIdeq{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers?$filter=containerTypeIdeq{id}andviewpoint/effectiveRoleeq'principalOwner'` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/activate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/archive` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/columns` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/columns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/customProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/customProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/customProperties/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/drive` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/lock` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/migrationJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/migrationJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/migrationJobs/{id}/progressEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/permissions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/permissions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/permissions(email='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions(email='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/permissions(email='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/permissions(userPrincipalName='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions(userPrincipalName='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/permissions(userPrincipalName='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/permissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/provisionMigrationContainers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/recycleBin` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/recycleBin` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/recycleBin/items` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/recycleBin/items` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/recycleBin/items(driveItemId={id})/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/recycleBin/items/delete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/recycleBin/items/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/recycleBin/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups/removeAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups/replaceAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containers/{id}/sharePointGroups` | v1.0, beta | Application | Application |  |  |
| POST | `/storage/fileStorage/containers/{id}/sharePointGroups` | v1.0, beta | Application | Application |  |  |
| GET | `/storage/fileStorage/containers/{id}/sharePointGroups/{id}` | v1.0, beta | Application | Application |  |  |
| PATCH | `/storage/fileStorage/containers/{id}/sharePointGroups/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/sharePointGroups/{id}` | v1.0, beta | Application | Application |  |  |
| GET | `/storage/fileStorage/containers/{id}/sharePointGroups/{id}/members` | v1.0, beta | Application | Application |  |  |
| POST | `/storage/fileStorage/containers/{id}/sharePointGroups/{id}/members` | v1.0, beta | Application | Application |  |  |
| GET | `/storage/fileStorage/containers/{id}/sharePointGroups/{id}/members/{id}` | v1.0, beta | Application | Application |  |  |
| DELETE | `/storage/fileStorage/containers/{id}/sharePointGroups/{id}/members/{id}` | v1.0, beta | Application | Application |  |  |
| POST | `/storage/fileStorage/containers/{id}/unarchive` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/unlock` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/deletedContainers?$filter=containerTypeIdeq{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/deletedContainers/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/deletedContainers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/storage/fileStorage/deletedContainers/{id}/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [booleanColumn](https://learn.microsoft.com/graph/api/resources/booleancolumn?view=graph-rest-1.0)
- [ChoiceColumn](https://learn.microsoft.com/graph/api/resources/choicecolumn?view=graph-rest-1.0)
- [columnDefinition](https://learn.microsoft.com/graph/api/resources/columndefinition?view=graph-rest-1.0)
- [CurrencyColumn](https://learn.microsoft.com/graph/api/resources/currencycolumn?view=graph-rest-1.0)
- [DateTimeColumn](https://learn.microsoft.com/graph/api/resources/datetimecolumn?view=graph-rest-1.0)
- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [fileStorageContainerCustomPropertyDictionary](https://learn.microsoft.com/graph/api/resources/filestoragecontainercustompropertydictionary?view=graph-rest-1.0)
- [fileStorageContainerCustomPropertyValue](https://learn.microsoft.com/graph/api/resources/filestoragecontainercustompropertyvalue?view=graph-rest-1.0)
- [fileStorageContainerSettings](https://learn.microsoft.com/graph/api/resources/filestoragecontainersettings?view=graph-rest-1.0)
- [hyperlinkOrPictureColumn](https://learn.microsoft.com/graph/api/resources/hyperlinkorpicturecolumn?view=graph-rest-1.0)
- [NumberColumn](https://learn.microsoft.com/graph/api/resources/numbercolumn?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [PersonOrGroupColumn](https://learn.microsoft.com/graph/api/resources/personorgroupcolumn?view=graph-rest-1.0)
- [recycleBin](https://learn.microsoft.com/graph/api/resources/recyclebin?view=graph-rest-1.0)
- [recycleBinItem](https://learn.microsoft.com/graph/api/resources/recyclebinitem?view=graph-rest-1.0)
- [recycleBinSettings](https://learn.microsoft.com/graph/api/resources/recyclebinsettings?view=graph-rest-1.0)
- [sharePointGroup](https://learn.microsoft.com/graph/api/resources/sharepointgroup?view=graph-rest-1.0)
- [sharePointGroupMember](https://learn.microsoft.com/graph/api/resources/sharepointgroupmember?view=graph-rest-1.0)
- [sharePointIdentitySet](https://learn.microsoft.com/graph/api/resources/sharepointidentityset?view=graph-rest-1.0)
- [sharePointMigrationContainerInfo](https://learn.microsoft.com/graph/api/resources/sharepointmigrationcontainerinfo?view=graph-rest-1.0)
- [sharePointMigrationEvent](https://learn.microsoft.com/graph/api/resources/sharepointmigrationevent?view=graph-rest-1.0)
- [sharePointMigrationJob](https://learn.microsoft.com/graph/api/resources/sharepointmigrationjob?view=graph-rest-1.0)
- [siteArchivalDetails](https://learn.microsoft.com/graph/api/resources/sitearchivaldetails?view=graph-rest-1.0)
- [TextColumn](https://learn.microsoft.com/graph/api/resources/textcolumn?view=graph-rest-1.0)
