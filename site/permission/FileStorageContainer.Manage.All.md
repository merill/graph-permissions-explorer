# FileStorageContainer.Manage.All

> Allows the application to utilize the file storage container administration capabilities on behalf of an administrator user.

Source: https://graphpermissions.merill.net/permission/FileStorageContainer.Manage.All.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Manage all file storage containers
- Description: Allows the application to utilize the file storage container administration capabilities on behalf of an administrator user.
- ID: 527b6d64-cdf5-4b8b-b336-4aa0b8ca2ce5
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (38)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/storage/fileStorage/containers?$filter=containerTypeIdeq{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers?$filter=containerTypeIdeq{id}andviewpoint/effectiveRoleeq'principalOwner'` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containers/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/containers/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/archive` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containers/{id}/columns` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/lock` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/permanentDelete` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers/{id}/permissions` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/permissions` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers/{id}/permissions(email='{id}')` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions(email='{id}')` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/containers/{id}/permissions(email='{id}')` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers/{id}/permissions(userPrincipalName='{id}')` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions(userPrincipalName='{id}')` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/containers/{id}/permissions(userPrincipalName='{id}')` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers/{id}/permissions/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containers/{id}/permissions/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/containers/{id}/permissions/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups/removeAll` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/restrictedAccessControlPolicy/groups/replaceAll` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/transferPrincipalOwnership` | beta | Delegated | Delegated |  |  |
| POST | `/storage/fileStorage/containers/{id}/unarchive` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/containers/{id}/unlock` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containers/getByUser(userObjectId={id},role='{id}')` | beta | Delegated | Delegated |  |  |
| GET | `/storage/fileStorage/containers/getByUser(userObjectId={id})` | beta | Delegated | Delegated |  |  |
| GET | `/storage/fileStorage/containers/getByUser(userPrincipalName='{id}',role='{id}')` | beta | Delegated | Delegated |  |  |
| GET | `/storage/fileStorage/containers/getByUser(userPrincipalName='{id}')` | beta | Delegated | Delegated |  |  |
| GET | `/storage/fileStorage/deletedContainers?$filter=containerTypeIdeq{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| GET | `/storage/fileStorage/deletedContainers/{id}` | beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/deletedContainers/{id}` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |
| POST | `/storage/fileStorage/deletedContainers/{id}/restore` | v1.0, beta | Delegated |  | FileStorageContainer.Selected (Delegated) |  |

## Data it exposes

- [columnDefinition](https://learn.microsoft.com/graph/api/resources/columndefinition?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/identityset?view=graph-rest-1.0)
- [Permission](https://learn.microsoft.com/graph/api/resources/permission?view=graph-rest-1.0)
- [sharePointIdentitySet](https://learn.microsoft.com/graph/api/resources/sharepointidentityset?view=graph-rest-1.0)
- [siteArchivalDetails](https://learn.microsoft.com/graph/api/resources/sitearchivaldetails?view=graph-rest-1.0)
