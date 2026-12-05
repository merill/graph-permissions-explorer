# SynchronizationData-User.Upload

> Allows the app to upload bulk user data to the identity synchronization service, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SynchronizationData-User.Upload.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Upload user data to the identity synchronization service
- Description: Allows the application to upload bulk user data to the identity synchronization service, without a signed-in user.
- ID: db31e92a-b9ea-4d87-bf6a-75a37a9ca35a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Upload user data to the identity synchronization service
- Description: Allows the app to upload bulk user data to the identity synchronization service, on behalf of the signed-in user.
- ID: 1a2e7420-4e92-4d2b-94cb-fb2952e9ddf7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/bulkUpload` | v1.0, beta | Application, Delegated | Delegated | SynchronizationData-User.Upload.OwnedBy (Application) |  |

## Data it exposes

- [bulkUpload](https://learn.microsoft.com/graph/api/resources/synchronization-bulkupload?view=graph-rest-1.0)
