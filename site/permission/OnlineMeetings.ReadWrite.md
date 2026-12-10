# OnlineMeetings.ReadWrite

> Allows the app to read and create online meetings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OnlineMeetings.ReadWrite.html
Last changed: 2026-12-05 (16 APIs added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and create user's online meetings
- Description: Allows the app to read and create online meetings on behalf of the signed-in user.
- ID: a65f2972-a4f8-4f5e-afd7-69ccb046d5dc
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/cloud-communication-online-meeting-application-access-policy) to allow apps to access online meetings on behalf of a user.

## APIs (58)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/app/onlinemeetings` | beta | Delegated |  | OnlineMeetings.Read (Delegated) |  |
| GET | `/communications/onlinemeetings` | v1.0, beta | Delegated |  | OnlineMeetings.Read (Delegated) | Get-MgCommunicationOnlineMeeting, Get-MgBetaCommunicationOnlineMeeting |
| GET | `/communications/onlinemeetings/getActiveMeetingDetails(callConversationId={id})` | v1.0, beta | Delegated |  | OnlineMeetings.Read (Delegated) |  |
| GET | `/me/communications/meetingTemplates` | beta | Delegated |  | OnlineMeetings.Read (Delegated) |  |
| POST | `/me/onlineMeetings` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnlineMeeting, New-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings?$filter=joinMeetingIdSettings/joinMeetingId%20eq%20'{id}'` | v1.0, beta | Delegated |  | OnlineMeetings.Read (Delegated) | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings?$filter=JoinWebUrl%20eq%20'{id}'` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| PATCH | `/me/onlineMeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserOnlineMeeting, Update-MgBetaUserOnlineMeeting |
| DELETE | `/me/onlineMeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserOnlineMeeting, Remove-MgBetaUserOnlineMeeting |
| GET | `/me/onlinemeetings/{id}/alternativerecording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingAlternativeRecording |
| GET | `/me/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated |  | VirtualAppointment.Read (Delegated) | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
| GET | `/me/onlinemeetings/{id}/recording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingRecording |
| GET | `/me/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistration |
| POST | `/me/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  | Update-MgBetaUserOnlineMeetingRegistration |
| DELETE | `/me/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  | Remove-MgBetaUserOnlineMeetingRegistration |
| GET | `/me/onlineMeetings/{id}/registration/customQuestions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| PATCH | `/me/onlineMeetings/{id}/registration/customQuestions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| DELETE | `/me/onlineMeetings/{id}/registration/customQuestions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| GET | `/me/onlineMeetings/{id}/registration/microsoft.graph.meetingRegistration/customQuestions` | beta | Delegated | Delegated |  |  |
| POST | `/me/onlineMeetings/{id}/registration/microsoft.graph.meetingRegistration/customQuestions` | beta | Delegated | Delegated |  |  |
| GET | `/me/onlineMeetings/{id}/registration/registrants` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationRegistrant |
| POST | `/me/onlineMeetings/{id}/registration/registrants` | beta | Delegated | Delegated |  | New-MgBetaUserOnlineMeetingRegistrationRegistrant |
| DELETE | `/me/onlineMeetings/{id}/registration/registrants/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOnlineMeetingRegistrationRegistrant |
| GET | `/me/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| PUT | `/me/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| PATCH | `/me/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| POST | `/me/onlineMeetings/createOrGet` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/onlinemeetings/getActiveMeetingDetails(callConversationId={id})` | v1.0, beta | Delegated |  | OnlineMeetings.Read (Delegated) |  |
| GET | `/users/{id}/communications/meetingTemplates` | beta | Delegated |  | OnlineMeetings.Read (Delegated) |  |
| GET | `/users/{id}/onlinemeetings` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| POST | `/users/{id}/onlinemeetings` | v1.0, beta | Delegated | Delegated |  | New-MgUserOnlineMeeting, New-MgBetaUserOnlineMeeting |
| GET | `/users/{id}/onlinemeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| PATCH | `/users/{id}/onlinemeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserOnlineMeeting, Update-MgBetaUserOnlineMeeting |
| DELETE | `/users/{id}/onlinemeetings/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserOnlineMeeting, Remove-MgBetaUserOnlineMeeting |
| GET | `/users/{id}/onlinemeetings/{id}/alternativerecording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingAlternativeRecording |
| GET | `/users/{id}/onlineMeetings/{id}/getVirtualAppointmentJoinWebUrl` | v1.0, beta | Delegated |  | VirtualAppointment.Read (Delegated) | Get-MgUserOnlineMeetingVirtualAppointmentJoinWebUrl, Get-MgBetaUserOnlineMeetingVirtualAppointmentJoinWebUrl |
| GET | `/users/{id}/onlinemeetings/{id}/recording` | beta | Delegated |  | OnlineMeetingArtifact.Read.All (Delegated) | Get-MgBetaUserOnlineMeetingRecording |
| PATCH | `/users/{id}/onlinemeetings/{id}/registration` | beta | Delegated | Delegated |  | Update-MgBetaUserOnlineMeetingRegistration |
| GET | `/users/{id}/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistration |
| POST | `/users/{id}/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/onlineMeetings/{id}/registration` | beta | Delegated | Delegated |  | Remove-MgBetaUserOnlineMeetingRegistration |
| GET | `/users/{id}/onlinemeetings/{id}/registration/customquestions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| PATCH | `/users/{id}/onlinemeetings/{id}/registration/customquestions/{id}` | beta | Delegated | Delegated |  | Update-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| DELETE | `/users/{id}/onlinemeetings/{id}/registration/customquestions/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOnlineMeetingRegistrationCustomQuestion |
| GET | `/users/{id}/onlinemeetings/{id}/registration/microsoft.graph.meetingregistration/customquestions` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/onlinemeetings/{id}/registration/microsoft.graph.meetingregistration/customquestions` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/onlineMeetings/{id}/registration/registrants` | beta | Delegated | Delegated |  | Get-MgBetaUserOnlineMeetingRegistrationRegistrant |
| POST | `/users/{id}/onlineMeetings/{id}/registration/registrants` | beta | Delegated | Delegated |  | New-MgBetaUserOnlineMeetingRegistrationRegistrant |
| DELETE | `/users/{id}/onlineMeetings/{id}/registration/registrants/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserOnlineMeetingRegistrationRegistrant |
| GET | `/users/{id}/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| PUT | `/users/{id}/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/onlineMeetings/{id}/virtualAppointment` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/onlinemeetings/createorget` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/onlinemeetings/getActiveMeetingDetails(callConversationId={id})` | v1.0, beta | Delegated |  | OnlineMeetings.Read (Delegated) |  |

## Data it exposes

- [broadcastMeetingSettings](https://learn.microsoft.com/graph/api/resources/broadcastmeetingsettings?view=graph-rest-1.0)
- [chatInfo](https://learn.microsoft.com/graph/api/resources/chatinfo?view=graph-rest-1.0)
- [externalmeetingregistrant](https://learn.microsoft.com/graph/api/resources/externalmeetingregistrant?view=graph-rest-1.0)
- [externalmeetingregistration](https://learn.microsoft.com/graph/api/resources/externalmeetingregistration?view=graph-rest-1.0)
- [joinMeetingIdSettings](https://learn.microsoft.com/graph/api/resources/joinmeetingidsettings?view=graph-rest-1.0)
- [lobbyBypassSettings](https://learn.microsoft.com/graph/api/resources/lobbybypasssettings?view=graph-rest-1.0)
- [meetingParticipants](https://learn.microsoft.com/graph/api/resources/meetingparticipants?view=graph-rest-1.0)
- [meetingregistrant](https://learn.microsoft.com/graph/api/resources/meetingregistrant?view=graph-rest-1.0)
- [meetingregistration](https://learn.microsoft.com/graph/api/resources/meetingregistration?view=graph-rest-1.0)
- [meetingRegistrationQuestion](https://learn.microsoft.com/graph/api/resources/meetingregistrationquestion?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [onlineMeetingBase](https://learn.microsoft.com/graph/api/resources/onlinemeetingbase?view=graph-rest-1.0)
- [onlineMeetingSensitivityLabelAssignment](https://learn.microsoft.com/graph/api/resources/onlinemeetingsensitivitylabelassignment?view=graph-rest-1.0)
- [virtualappointment](https://learn.microsoft.com/graph/api/resources/virtualappointment?view=graph-rest-1.0)
- [virtualAppointmentSettings](https://learn.microsoft.com/graph/api/resources/virtualappointmentsettings?view=graph-rest-1.0)
- [virtualAppointmentUser](https://learn.microsoft.com/graph/api/resources/virtualappointmentuser?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
- [watermarkProtectionValues](https://learn.microsoft.com/graph/api/resources/watermarkprotectionvalues?view=graph-rest-1.0)
