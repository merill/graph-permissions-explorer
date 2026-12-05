# VirtualEventRegistration-Anon.ReadWrite.Chat

> 

Source: https://graphpermissions.merill.net/permission/VirtualEventRegistration-Anon.ReadWrite.Chat.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/solutions/virtualEvents/webinars/{id}/registrations` | v1.0, beta | Application | Application |  | New-MgVirtualEventWebinarRegistration, New-MgBetaVirtualEventWebinarRegistration |
| POST | `/solutions/virtualEvents/webinars/{id}/registrations/{id}/cancel` | v1.0, beta | Application | Application |  | Stop-MgVirtualEventWebinarRegistration, Stop-MgBetaVirtualEventWebinarRegistration |

## Data it exposes

- [virtualEventExternalRegistrationInformation](https://learn.microsoft.com/graph/api/resources/virtualeventexternalregistrationinformation?view=graph-rest-1.0)
- [virtualEventRegistration](https://learn.microsoft.com/graph/api/resources/virtualeventregistration?view=graph-rest-1.0)
- [virtualEventRegistrationQuestionAnswer](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationquestionanswer?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
