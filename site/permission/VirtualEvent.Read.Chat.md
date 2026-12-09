# VirtualEvent.Read.Chat

> 

Source: https://graphpermissions.merill.net/permission/VirtualEvent.Read.Chat.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/virtualEvents/townhalls/{id}` | v1.0, beta | Application | Application |  | Get-MgVirtualEventTownhall, Get-MgBetaVirtualEventTownhall |
| GET | `/solutions/virtualEvents/webinars/{id}` | v1.0, beta | Application | Application |  | Get-MgBetaVirtualEventWebinar, Get-MgVirtualEventWebinar |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations` | v1.0, beta | Application | Application |  | Get-MgVirtualEventWebinarRegistration, Get-MgBetaVirtualEventWebinarRegistration |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations?$filter=emaileq'{id}'` | beta | Application | Application |  | Get-MgBetaVirtualEventWebinarRegistration |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations?$filter=userIdeq'{id}'` | beta | Application | Application |  | Get-MgBetaVirtualEventWebinarRegistration |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations/{id}` | v1.0, beta | Application | Application |  | Get-MgVirtualEventWebinarRegistration, Get-MgBetaVirtualEventWebinarRegistration |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations/{id}/sessions` | v1.0, beta | Application | Application |  | Get-MgVirtualEventWebinarRegistrationSession, Get-MgBetaVirtualEventWebinarRegistrationSession |
| GET | `/solutions/virtualEvents/webinars/getByUserIdAndRole(userId='{id}',role='{id}')` | v1.0, beta | Application | Application |  | Get-MgVirtualEventWebinarByUserIdAndRole, Get-MgBetaVirtualEventWebinarByUserIdAndRole |

## Data it exposes

- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [virtualEventRegistration](https://learn.microsoft.com/graph/api/resources/virtualeventregistration?view=graph-rest-1.0)
- [virtualEventSession](https://learn.microsoft.com/graph/api/resources/virtualeventsession?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
