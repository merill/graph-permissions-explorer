# ServiceMessageViewpoint.Write

> Allows the app to update service announcement messages' user status on behalf of the signed-in user. The message status can be marked as read, archive, or favorite.

Source: https://graphpermissions.merill.net/permission/ServiceMessageViewpoint.Write.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Update user status on service announcement messages
- Description: Allows the app to update service announcement messages' user status on behalf of the signed-in user. The message status can be marked as read, archive, or favorite.
- ID: 636e1b0b-1cc2-4b1c-9aa9-4eeed9b9761b
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/serviceAnnouncement/messages/archive` | v1.0, beta | Delegated | Delegated |  | Invoke-MgArchiveServiceAnnouncementMessage, Invoke-MgBetaArchiveServiceAnnouncementMessage |
| POST | `/admin/serviceAnnouncement/messages/favorite` | v1.0, beta | Delegated | Delegated |  | Invoke-MgFavoriteServiceAnnouncementMessage, Invoke-MgBetaFavoriteServiceAnnouncementMessage |
| POST | `/admin/serviceAnnouncement/messages/markRead` | v1.0, beta | Delegated | Delegated |  | Invoke-MgMarkServiceAnnouncementMessageRead, Invoke-MgBetaMarkServiceAnnouncementMessageRead |
| POST | `/admin/serviceAnnouncement/messages/markUnread` | v1.0, beta | Delegated | Delegated |  | Invoke-MgMarkServiceAnnouncementMessageUnread, Invoke-MgBetaMarkServiceAnnouncementMessageUnread |
| POST | `/admin/serviceAnnouncement/messages/unarchive` | v1.0, beta | Delegated | Delegated |  | Invoke-MgUnarchiveServiceAnnouncementMessage, Invoke-MgBetaUnarchiveServiceAnnouncementMessage |
| POST | `/admin/serviceAnnouncement/messages/unfavorite` | v1.0, beta | Delegated | Delegated |  | Invoke-MgUnfavoriteServiceAnnouncementMessage, Invoke-MgBetaUnfavoriteServiceAnnouncementMessage |

## Data it exposes

- [serviceUpdateMessage](https://learn.microsoft.com/graph/api/resources/serviceupdatemessage?view=graph-rest-1.0)
