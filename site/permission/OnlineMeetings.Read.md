# OnlineMeetings.Read

> Allows the app to read online meeting details on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OnlineMeetings.Read.html
Last changed: 2026-12-05 (8 APIs added)
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read user's online meetings
- Description: Allows the app to read online meeting details on behalf of the signed-in user.
- ID: 9be106e1-f4e3-4df5-bdff-e4bc531cbe43
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/cloud-communication-online-meeting-application-access-policy) to allow apps to access online meetings on behalf of a user.

## APIs (28)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/app/onlinemeetings` | beta | Delegated | Delegated |  |  |
| GET | `/communications/onlinemeetings` | v1.0, beta | Delegated | Delegated |  | Get-MgCommunicationOnlineMeeting, Get-MgBetaCommunicationOnlineMeeting |
| GET | `/communications/onlinemeetings/getActiveMeetingDetails(callConversationId={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/communications/meetingTemplates` | beta | Delegated | Delegated |  |  |
| GET | `/me/onlineMeetings?$filter=joinMeetingIdSettings/joinMeetingId%20eq%20'{id}'` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings?$filter=JoinWebUrl%20eq%20'{id}'` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlinemeetings/{id}/alternativerecording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingAlternativeRecording |
| GET | `/me/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated |  | VirtualAppointment.Read (Delegated) | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
| GET | `/me/onlinemeetings/{id}/recording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingRecording |
| GET | `/me/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistration |
| GET | `/me/onlineMeetings/{id}/registration/customQuestions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| GET | `/me/onlineMeetings/{id}/registration/microsoft.graph.meetingRegistration/customQuestions` | beta | Delegated | Delegated |  |  |
| GET | `/me/onlineMeetings/{id}/registration/registrants` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationRegistrant |
| GET | `/me/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| GET | `/me/onlinemeetings/getActiveMeetingDetails(callConversationId={id})` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/communications/meetingTemplates` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/onlinemeetings` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/users/{id}/onlinemeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/users/{id}/onlinemeetings/{id}/alternativerecording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingAlternativeRecording |
| GET | `/users/{id}/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated |  | VirtualAppointment.Read (Delegated) | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
| GET | `/users/{id}/onlinemeetings/{id}/recording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingRecording |
| GET | `/users/{id}/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistration |
| GET | `/users/{id}/onlinemeetings/{id}/registration/customquestions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| GET | `/users/{id}/onlinemeetings/{id}/registration/microsoft.graph.meetingregistration/customquestions` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/onlineMeetings/{id}/registration/registrants` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationRegistrant |
| GET | `/users/{id}/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/onlinemeetings/getActiveMeetingDetails(callConversationId={id})` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [externalmeetingregistrant](https://learn.microsoft.com/graph/api/resources/externalmeetingregistrant?view=graph-rest-1.0)
- [externalmeetingregistration](https://learn.microsoft.com/graph/api/resources/externalmeetingregistration?view=graph-rest-1.0)
- [meetingregistrant](https://learn.microsoft.com/graph/api/resources/meetingregistrant?view=graph-rest-1.0)
- [meetingregistration](https://learn.microsoft.com/graph/api/resources/meetingregistration?view=graph-rest-1.0)
- [meetingRegistrationQuestion](https://learn.microsoft.com/graph/api/resources/meetingregistrationquestion?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [virtualappointment](https://learn.microsoft.com/graph/api/resources/virtualappointment?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
