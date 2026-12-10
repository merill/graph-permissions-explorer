# VirtualEvent.ReadWrite

> Allows the app to read and write virtual events for you

Source: https://graphpermissions.merill.net/permission/VirtualEvent.ReadWrite.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write your virtual events
- Description: Allows the app to read and write virtual events for you
- ID: d38d189c-e29b-4344-8b3b-829bfa81380b
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (43)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/solutions/virtualEvents/townhalls` | v1.0, beta | Delegated | Delegated |  | New-MgVirtualEventTownhall, New-MgBetaVirtualEventTownhall |
| GET | `/solutions/virtualEvents/townhalls/{id}` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventTownhall, Get-MgBetaVirtualEventTownhall |
| PATCH | `/solutions/virtualEvents/townhalls/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgVirtualEventTownhall, Update-MgBetaVirtualEventTownhall |
| POST | `/solutions/virtualEvents/townhalls/{id}/cancel` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/solutions/virtualEvents/townhalls/{id}/presenters` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventTownhallPresenter, Get-MgBetaVirtualEventTownhallPresenter |
| POST | `/solutions/virtualEvents/townhalls/{id}/presenters` | v1.0, beta | Delegated | Delegated |  | New-MgVirtualEventTownhallPresenter, New-MgBetaVirtualEventTownhallPresenter |
| GET | `/solutions/virtualEvents/townhalls/{id}/presenters/{id}` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventTownhallPresenter, Get-MgBetaVirtualEventTownhallPresenter |
| PATCH | `/solutions/virtualEvents/townhalls/{id}/presenters/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgVirtualEventTownhallPresenter, Update-MgBetaVirtualEventTownhallPresenter |
| DELETE | `/solutions/virtualEvents/townhalls/{id}/presenters/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgVirtualEventTownhallPresenter, Remove-MgBetaVirtualEventTownhallPresenter |
| GET | `/solutions/virtualEvents/townhalls/{id}/presenters/{id}/sessions` | beta | Delegated |  |  | Get-MgBetaVirtualEventTownhallPresenterSession |
| POST | `/solutions/virtualEvents/townhalls/{id}/publish` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/solutions/virtualEvents/townhalls/{id}/registrationConfiguration` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventTownhallRegistrationConfiguration, Get-MgBetaVirtualEventTownhallRegistrationConfiguration |
| POST | `/solutions/virtualEvents/townhalls/{id}/registrationConfiguration/questions` | beta | Delegated | Delegated |  | New-MgBetaVirtualEventTownhallRegistrationConfigurationQuestion |
| DELETE | `/solutions/virtualEvents/townhalls/{id}/registrationConfiguration/questions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaVirtualEventTownhallRegistrationConfigurationQuestion |
| GET | `/solutions/virtualEvents/townhalls/{id}/sessions` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventTownhallSession, Get-MgBetaVirtualEventTownhallSession |
| GET | `/solutions/virtualEvents/townhalls/{id}/sessions/{id}` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventTownhallSession, Get-MgBetaVirtualEventTownhallSession |
| GET | `/solutions/virtualEvents/townhalls/{id}/sessions/{id}/presenters` | beta | Delegated |  |  | Get-MgBetaVirtualEventTownhallSessionPresenter |
| POST | `/solutions/virtualEvents/townhalls/{id}/setExternalEventInformation` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/solutions/virtualEvents/townhalls/getByUserRole(role='{id}')` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventTownhallByUserRole, Get-MgBetaVirtualEventTownhallByUserRole |
| POST | `/solutions/virtualEvents/webinars` | v1.0, beta | Delegated | Delegated |  | New-MgVirtualEventWebinar, New-MgBetaVirtualEventWebinar |
| GET | `/solutions/virtualEvents/webinars/{id}` | v1.0, beta | Delegated |  |  | Get-MgBetaVirtualEventWebinar, Get-MgVirtualEventWebinar |
| PATCH | `/solutions/virtualEvents/webinars/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgVirtualEventWebinar, Update-MgBetaVirtualEventWebinar |
| POST | `/solutions/virtualEvents/webinars/{id}/cancel` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/solutions/virtualEvents/webinars/{id}/presenters` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarPresenter, Get-MgBetaVirtualEventWebinarPresenter |
| POST | `/solutions/virtualEvents/webinars/{id}/presenters` | v1.0, beta | Delegated | Delegated |  | New-MgVirtualEventWebinarPresenter, New-MgBetaVirtualEventWebinarPresenter |
| GET | `/solutions/virtualEvents/webinars/{id}/presenters/{id}` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarPresenter, Get-MgBetaVirtualEventWebinarPresenter |
| PATCH | `/solutions/virtualEvents/webinars/{id}/presenters/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgVirtualEventWebinarPresenter, Update-MgBetaVirtualEventWebinarPresenter |
| DELETE | `/solutions/virtualEvents/webinars/{id}/presenters/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgVirtualEventWebinarPresenter, Remove-MgBetaVirtualEventWebinarPresenter |
| POST | `/solutions/virtualEvents/webinars/{id}/publish` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/solutions/virtualEvents/webinars/{id}/registrationConfiguration` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarRegistrationConfiguration, Get-MgBetaVirtualEventWebinarRegistrationConfiguration |
| POST | `/solutions/virtualEvents/webinars/{id}/registrationConfiguration/questions` | v1.0, beta | Delegated | Delegated |  | New-MgVirtualEventWebinarRegistrationConfigurationQuestion, New-MgBetaVirtualEventWebinarRegistrationConfigurationQuestion |
| DELETE | `/solutions/virtualEvents/webinars/{id}/registrationConfiguration/questions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgVirtualEventWebinarRegistrationConfigurationQuestion, Remove-MgBetaVirtualEventWebinarRegistrationConfigurationQuestion |
| POST | `/solutions/virtualEvents/webinars/{id}/registrations` | v1.0, beta | Delegated | Delegated |  | New-MgVirtualEventWebinarRegistration, New-MgBetaVirtualEventWebinarRegistration |
| GET | `/solutions/virtualEvents/webinars/{id}/registrations/{id}` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarRegistration, Get-MgBetaVirtualEventWebinarRegistration |
| PATCH | `/solutions/virtualEvents/webinars/{id}/registrations/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgVirtualEventWebinarRegistration, Update-MgBetaVirtualEventWebinarRegistration |
| POST | `/solutions/virtualEvents/webinars/{id}/registrations/{id}/approve` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/solutions/virtualEvents/webinars/{id}/registrations/{id}/cancel` | v1.0, beta | Delegated | Delegated |  | Stop-MgVirtualEventWebinarRegistration, Stop-MgBetaVirtualEventWebinarRegistration |
| POST | `/solutions/virtualEvents/webinars/{id}/registrations/{id}/reject` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/solutions/virtualEvents/webinars/{id}/sessions` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarSession, Get-MgBetaVirtualEventWebinarSession |
| GET | `/solutions/virtualEvents/webinars/{id}/sessions/{id}` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarSession, Get-MgBetaVirtualEventWebinarSession |
| POST | `/solutions/virtualEvents/webinars/{id}/setExternalEventInformation` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/solutions/virtualEvents/webinars/getByUserIdAndRole(userId='{id}',role='{id}')` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarByUserIdAndRole, Get-MgBetaVirtualEventWebinarByUserIdAndRole |
| GET | `/solutions/virtualEvents/webinars/getByUserRole(role='{id}')` | v1.0, beta | Delegated |  |  | Get-MgVirtualEventWebinarByUserRole, Get-MgBetaVirtualEventWebinarByUserRole |

## Data it exposes

- [communicationsGuestIdentity](https://learn.microsoft.com/graph/api/resources/communicationsguestidentity?view=graph-rest-1.0)
- [communicationsUserIdentity](https://learn.microsoft.com/graph/api/resources/communicationsuseridentity?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [virtualEvent](https://learn.microsoft.com/graph/api/resources/virtualevent?view=graph-rest-1.0)
- [virtualEventExternalInformation](https://learn.microsoft.com/graph/api/resources/virtualeventexternalinformation?view=graph-rest-1.0)
- [virtualEventExternalRegistrationInformation](https://learn.microsoft.com/graph/api/resources/virtualeventexternalregistrationinformation?view=graph-rest-1.0)
- [virtualEventPresenter](https://learn.microsoft.com/graph/api/resources/virtualeventpresenter?view=graph-rest-1.0)
- [virtualEventPresenterDetails](https://learn.microsoft.com/graph/api/resources/virtualeventpresenterdetails?view=graph-rest-1.0)
- [virtualEventRegistration](https://learn.microsoft.com/graph/api/resources/virtualeventregistration?view=graph-rest-1.0)
- [virtualEventRegistrationCustomQuestion](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationcustomquestion?view=graph-rest-1.0)
- [virtualEventRegistrationPredefinedQuestion](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationpredefinedquestion?view=graph-rest-1.0)
- [virtualEventRegistrationQuestionAnswer](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationquestionanswer?view=graph-rest-1.0)
- [virtualEventRegistrationQuestionBase](https://learn.microsoft.com/graph/api/resources/virtualeventregistrationquestionbase?view=graph-rest-1.0)
- [virtualEventSession](https://learn.microsoft.com/graph/api/resources/virtualeventsession?view=graph-rest-1.0)
- [virtualEventSettings](https://learn.microsoft.com/graph/api/resources/virtualeventsettings?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventTownhallRegistrationConfiguration](https://learn.microsoft.com/graph/api/resources/virtualeventtownhallregistrationconfiguration?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
- [virtualEventWebinarRegistrationConfiguration](https://learn.microsoft.com/graph/api/resources/virtualeventwebinarregistrationconfiguration?view=graph-rest-1.0)
