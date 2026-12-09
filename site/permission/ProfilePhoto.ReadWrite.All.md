# ProfilePhoto.ReadWrite.All

> Allows the app to read and write all profile photos of users and groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ProfilePhoto.ReadWrite.All.html
Last changed: 2026-12-05 (6 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write profile photo of a user or group
- Description: Allows the app to read and write all profile photos of users and groups, without a signed-in user
- ID: 27baa7f6-5dfb-4ba8-b1d3-1e812c143013
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write profile photo of a user or group
- Description: Allows the app to read and write all profile photos of users and groups, on behalf of the signed-in user.
- ID: f5b24df7-511e-48bb-ae88-643f023b55e1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (37)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/photo` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) | Get-MgGroupPhoto, Get-MgBetaGroupPhoto |
| PUT | `/groups/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/groups/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/groups/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupPhoto, Remove-MgBetaGroupPhoto |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/groups/{id}/photos` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) | Get-MgGroupPhoto, Get-MgBetaGroupPhoto |
| GET | `/groups/{id}/photos/{id}` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) |  |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/photo` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| PUT | `/me/photo` | v1.0, beta | Delegated |  | User.ReadWrite (Delegated) |  |
| PATCH | `/me/photo` | v1.0, beta | Delegated |  | User.ReadWrite (Delegated) |  |
| DELETE | `/me/photo` | v1.0, beta | Delegated |  | User.ReadWrite (Delegated) | Remove-MgUserPhoto, Remove-MgBetaUserPhoto |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| DELETE | `/me/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserPhotoContent, Remove-MgBetaUserPhotoContent |
| GET | `/me/photos` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/me/photos/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| PUT | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactFolderContactPhotoContent, Set-MgBetaUserContactFolderContactPhotoContent |
| PATCH | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| PUT | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgUserContactPhotoContent, Set-MgBetaUserContactPhotoContent |
| PATCH | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/joinedGroups/{id}/photos` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application) |  |
| GET | `/users/{id}/photo` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application), User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| PUT | `/users/{id}/photo` | v1.0, beta | Application, Delegated | Application | User.ReadWrite (Delegated) |  |
| PATCH | `/users/{id}/photo` | v1.0, beta | Application, Delegated | Application | User.ReadWrite (Delegated) |  |
| DELETE | `/users/{id}/photo` | v1.0, beta | Application, Delegated | Application | User.ReadWrite (Delegated) | Remove-MgUserPhoto, Remove-MgBetaUserPhoto |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated |  | Contacts.Read (Application) | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| DELETE | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserPhotoContent, Remove-MgBetaUserPhotoContent |
| GET | `/users/{id}/photos` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application), User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photos/{id}` | v1.0, beta | Application, Delegated |  | ProfilePhoto.Read.All (Application), User.Read (Delegated) |  |

## Data it exposes

- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
