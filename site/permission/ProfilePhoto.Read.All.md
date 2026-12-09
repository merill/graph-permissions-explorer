# ProfilePhoto.Read.All

> Allows the app to read all profile photos of users and groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ProfilePhoto.Read.All.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read profile photo of a user or group
- Description: Allows the app to read all profile photos of users and groups, without a signed-in user
- ID: e24d31aa-e1ab-4c80-85fe-23018690335d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read profile photo of a user or group
- Description: Allows the app to read all profile photos of users and groups, on behalf of the signed-in user.
- ID: 469cd065-729e-4dee-b1fa-d92e0fab6310
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/photo` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupPhoto, Get-MgBetaGroupPhoto |
| GET | `/groups/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupPhotoContent, Get-MgBetaGroupPhotoContent |
| GET | `/groups/{id}/photos` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupPhoto, Get-MgBetaGroupPhoto |
| GET | `/groups/{id}/photos/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/me/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/me/photo` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/me/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/me/photos` | v1.0, beta | Delegated |  | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/me/photos/{id}` | v1.0, beta | Delegated |  | User.Read (Delegated) |  |
| GET | `/teams/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTeamPhotoContent, Get-MgBetaTeamPhotoContent |
| GET | `/users/{id}/contactfolders/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactFolderContactPhotoContent, Get-MgBetaUserContactFolderContactPhotoContent |
| GET | `/users/{id}/contacts/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserContactPhotoContent, Get-MgBetaUserContactPhotoContent |
| GET | `/users/{id}/joinedGroups/{id}/photos` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/photo` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photo/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserPhotoContent, Get-MgBetaUserPhotoContent |
| GET | `/users/{id}/photos` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) | Get-MgUserPhoto, Get-MgBetaUserPhoto |
| GET | `/users/{id}/photos/{id}` | v1.0, beta | Application, Delegated | Application | User.Read (Delegated) |  |

## Data it exposes

- [profilePhoto](https://learn.microsoft.com/graph/api/resources/profilephoto?view=graph-rest-1.0)
