# FileStorageContainerTypeReg.Selected

> Allows the application to manage selected file storage container type registrations on behalf of the signed in user. The user must be a SharePoint Embedded Admin or Global Admin.

Source: https://graphpermissions.merill.net/permission/FileStorageContainerTypeReg.Selected.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Access selected file storage container type registrations
- Description: Allows the application to manage file storage container type registrations without a signed-in user.
- ID: 2dcc6599-bd30-442b-8f11-90f88ad441dc
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Access selected file storage container type registrations.
- Description: Allows the application to manage selected file storage container type registrations on behalf of the signed in user. The user must be a SharePoint Embedded Admin or Global Admin.
- ID: d1e4f63a-1569-475c-b9b2-bdc140405e38
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/storage/fileStorage/containerTypeRegistrations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containerTypeRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/storage/fileStorage/containerTypeRegistrations/{id}/applicationPermissionGrants/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [fileStorageContainer](https://learn.microsoft.com/graph/api/resources/filestoragecontainer?view=graph-rest-1.0)
- [fileStorageContainerType](https://learn.microsoft.com/graph/api/resources/filestoragecontainertype?view=graph-rest-1.0)
- [fileStorageContainerTypeAppPermissionGrant](https://learn.microsoft.com/graph/api/resources/filestoragecontainertypeapppermissiongrant?view=graph-rest-1.0)
- [fileStorageContainerTypeRegistration](https://learn.microsoft.com/graph/api/resources/filestoragecontainertyperegistration?view=graph-rest-1.0)
- [fileStorageContainerTypeRegistrationSettings](https://learn.microsoft.com/graph/api/resources/filestoragecontainertyperegistrationsettings?view=graph-rest-1.0)
- [fileStorageContainerTypeSettings](https://learn.microsoft.com/graph/api/resources/filestoragecontainertypesettings?view=graph-rest-1.0)
