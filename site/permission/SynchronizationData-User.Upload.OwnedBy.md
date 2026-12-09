# SynchronizationData-User.Upload.OwnedBy

> Allows the application to upload bulk user data to the identity synchronization service for apps that this application creates or owns, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/SynchronizationData-User.Upload.OwnedBy.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Upload user data to the identity sync service for apps that this application creates or owns
- Description: Allows the application to upload bulk user data to the identity synchronization service for apps that this application creates or owns, without a signed-in user.
- ID: 25c32ff3-849a-494b-b94f-20a8ac4e6774
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/servicePrincipals/{id}/synchronization/jobs/{id}/bulkUpload` | v1.0, beta | Application | Application |  |  |

## Data it exposes

- [bulkUpload](https://learn.microsoft.com/graph/api/resources/synchronization-bulkupload?view=graph-rest-1.0)
