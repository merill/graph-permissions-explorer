# ListItems.SelectedOperations.Selected

> Allow the application to access a subset of listitems on behalf of the signed in user.  The specific listitems and the permissions granted will be configured in SharePoint Online.

Source: https://graphpermissions.merill.net/permission/ListItems.SelectedOperations.Selected.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Access selected ListItems without a signed in user.
- Description: Allow the application to access a subset of listitems without a signed in user.  The specific listitems and the permissions granted will be configured in SharePoint Online.
- ID: de4e4161-a10a-4dfd-809c-e328d89aefeb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Access selected ListItems, on behalf of the signed-in user
- Description: Allow the application to access a subset of listitems on behalf of the signed in user.  The specific listitems and the permissions granted will be configured in SharePoint Online.
- ID: d6d361b3-211a-4191-9fa7-15f72de4aac4
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/drives/{id}/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) | New-MgDriveItemPermission, New-MgBetaDriveItemPermission |
| POST | `/groups/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| POST | `/me/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| POST | `/sites/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| DELETE | `/sites/{id}/lists/{id}/items/{id}/{id}` | beta | Application, Delegated |  |  |  |
| POST | `/users/{id}/drive/items/{id}/permissions` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |

## Data it exposes

- [drive](https://learn.microsoft.com/graph/api/resources/drive?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [listItem](https://learn.microsoft.com/graph/api/resources/listitem?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [sharePointGroup](https://learn.microsoft.com/graph/api/resources/sharepointgroup?view=graph-rest-1.0)
