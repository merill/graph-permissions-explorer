# FileStorageContainerTypeReg.Manage.All

> Allows the application to manage file storage container type registrations on behalf of the signed in user. The user must be a SharePoint Embedded Admin or Global Admin.

Source: https://graphpermissions.merill.net/permission/FileStorageContainerTypeReg.Manage.All.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Manage file storage container type registrations on behalf of the signed in user
- Description: Allows the application to manage file storage container type registrations on behalf of the signed in user. The user must be a SharePoint Embedded Admin or Global Admin.
- ID: c319a7df-930e-44c0-a43b-7e5e9c7f4f24
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/storage/fileStorage/containerTypeRegistrations` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| PUT | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| GET | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| PUT | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| PATCH | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |
| DELETE | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Delegated |  | FileStorageContainerTypeReg.Selected (Delegated) |  |

## Data it exposes

- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [fileStorageContainerType](https://learn.microsoft.com/graph/api/resources/filestoragecontainertype?view=graph-rest-1.0)
- [fileStorageContainerTypeAppPermissionGrant](https://learn.microsoft.com/graph/api/resources/filestoragecontainertypeapppermissiongrant?view=graph-rest-1.0)
- [fileStorageContainerTypeRegistration](https://learn.microsoft.com/graph/api/resources/filestoragecontainertyperegistration?view=graph-rest-1.0)
- [fileStorageContainerTypeRegistrationSettings](https://learn.microsoft.com/graph/api/resources/filestoragecontainertyperegistrationsettings?view=graph-rest-1.0)
- [fileStorageContainerTypeSettings](https://learn.microsoft.com/graph/api/resources/filestoragecontainertypesettings?view=graph-rest-1.0)
