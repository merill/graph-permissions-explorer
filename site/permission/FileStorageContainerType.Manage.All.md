# FileStorageContainerType.Manage.All

> Allows the application to manage file storage container types on behalf of the signed in user. The user must be a SharePoint Embedded Admin or Global Admin.

Source: https://graphpermissions.merill.net/permission/FileStorageContainerType.Manage.All.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Manage file storage container types on behalf of the signed in user
- Description: Allows the application to manage file storage container types on behalf of the signed in user. The user must be a SharePoint Embedded Admin or Global Admin.
- ID: 8e6ec84c-5fcd-4cc7-ac8a-2296efc0ed9b
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/storage/fileStorage/containerTypes` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/storage/fileStorage/containerTypes` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/storage/fileStorage/containerTypes/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/storage/fileStorage/containerTypes/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/storage/fileStorage/containerTypes/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/storage/fileStorage/containerTypes/{id}/permissions` | beta | Delegated | Delegated |  |  |
| POST | `/storage/fileStorage/containerTypes/{id}/permissions` | beta | Delegated | Delegated |  |  |
| GET | `/storage/fileStorage/containerTypes/{id}/permissions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/storage/fileStorage/containerTypes/{id}/permissions/{id}` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [fileStorageContainerType](https://learn.microsoft.com/graph/api/resources/filestoragecontainertype?view=graph-rest-1.0)
- [fileStorageContainerTypeRegistration](https://learn.microsoft.com/graph/api/resources/filestoragecontainertyperegistration?view=graph-rest-1.0)
- [fileStorageContainerTypeSettings](https://learn.microsoft.com/graph/api/resources/filestoragecontainertypesettings?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [sharePointIdentitySet](https://learn.microsoft.com/graph/api/resources/sharepointidentityset?view=graph-rest-1.0)
