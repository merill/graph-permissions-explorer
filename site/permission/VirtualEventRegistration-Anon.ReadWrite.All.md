# VirtualEventRegistration-Anon.ReadWrite.All

> Allows the app to read and write anonymous users' virtual event registrations, without a signed-in user

Source: https://graphpermissions.merill.net/permission/VirtualEventRegistration-Anon.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write anonymous users' virtual event registrations
- Description: Allows the app to read and write anonymous users' virtual event registrations, without a signed-in user
- ID: 23211fc1-f9d1-4e8e-8e9e-08a5d0a109bb
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/solutions/virtualEvents/webinars/{id}/registrations` | v1.0, beta | Application |  | VirtualEventRegistration-Anon.ReadWrite.Chat (Application) | New-MgVirtualEventWebinarRegistration, New-MgBetaVirtualEventWebinarRegistration |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations/{id}` | v1.0, beta | Application |  | VirtualEvent.Read.Chat (Application) | Get-MgVirtualEventWebinarRegistration, Get-MgBetaVirtualEventWebinarRegistration |

## Data it exposes

- [virtualEventExternalRegistrationInformation](https://learn.microsoft.com/graph/api/resources/virtualeventexternalregistrationinformation?view=graph-rest-1.0)
- [virtualEventRegistration](https://learn.microsoft.com/graph/api/resources/virtualeventregistration?view=graph-rest-1.0)
- [virtualEventRegistrationQuestionAnswer](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationquestionanswer?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
