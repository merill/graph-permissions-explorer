# ServiceMessage.Read.All

> Allows the app to read your tenant's service announcement messages on behalf of the signed-in user. Messages may include information about new or changed features.

Source: https://graphpermissions.merill.net/permission/ServiceMessage.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read service messages
- Description: Allows the app to read your tenant's service announcement messages, without a signed-in user. Messages may include information about new or changed features.
- ID: 1b620472-6534-4fe6-9df2-4680e8aa28ec
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read service announcement messages
- Description: Allows the app to read your tenant's service announcement messages on behalf of the signed-in user. Messages may include information about new or changed features.
- ID: eda39fa6-f8cf-4c3c-a909-432c683e4c9b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/serviceAnnouncement/messages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementMessage, Get-MgBetaServiceAnnouncementMessage |
| GET | `/admin/serviceAnnouncement/messages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementMessage, Get-MgBetaServiceAnnouncementMessage |
| GET | `/admin/serviceAnnouncement/messages/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementMessageAttachment, Get-MgBetaServiceAnnouncementMessageAttachment |
| GET | `/admin/serviceAnnouncement/messages/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServiceAnnouncementMessageAttachment, Get-MgBetaServiceAnnouncementMessageAttachment |

## Data it exposes

- [serviceAnnouncementAttachment](https://learn.microsoft.com/graph/api/resources/serviceannouncementattachment?view=graph-rest-1.0)
- [serviceUpdateMessage](https://learn.microsoft.com/graph/api/resources/serviceupdatemessage?view=graph-rest-1.0)
