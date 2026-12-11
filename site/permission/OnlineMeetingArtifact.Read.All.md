# OnlineMeetingArtifact.Read.All

> Allows the app to read online meeting artifacts on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OnlineMeetingArtifact.Read.All.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read online meeting artifacts
- Description: Allows the app to read online meeting artifacts in your organization, without a signed-in user.
- ID: df01ed3b-eb61-4eca-9965-6b3d789751b2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read user's online meeting artifacts
- Description: Allows the app to read online meeting artifacts on behalf of the signed-in user.
- ID: 110e5abb-a10c-4b59-8b55-9b4daa4ef743
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/cloud-communication-online-meeting-application-access-policy) to allow apps to access online meetings on behalf of a user.

## APIs (17)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/onlineMeetings?$filter=joinMeetingIdSettings/joinMeetingId%20eq%20'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings?$filter=JoinWebUrl%20eq%20'{id}'` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlineMeetings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeeting, Get-MgBetaUserOnlineMeeting |
| GET | `/me/onlinemeetings/{id}/alternativerecording` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserOnlineMeetingAlternativeRecording |
| GET | `/me/onlineMeetings/{id}/attendanceReports` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/me/onlineMeetings/{id}/attendanceReports/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/me/onlineMeetings/{id}/attendanceReports/{id}/attendanceRecords` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendanceReportAttendanceRecord, Get-MgBetaUserOnlineMeetingAttendanceReportAttendanceRecord |
| GET | `/me/onlinemeetings/{id}/attendeereport` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendeeReport, Get-MgBetaUserOnlineMeetingAttendeeReport |
| GET | `/me/onlinemeetings/{id}/meetingattendancereport` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/onlinemeetings/{id}/recording` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserOnlineMeetingRecording |
| GET | `/users/{id}/onlinemeetings/{id}/alternativerecording` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserOnlineMeetingAlternativeRecording |
| GET | `/users/{id}/onlineMeetings/{id}/attendanceReports` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/users/{id}/onlineMeetings/{id}/attendanceReports/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/users/{id}/onlineMeetings/{id}/attendanceReports/{id}/attendanceRecords` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendanceReportAttendanceRecord, Get-MgBetaUserOnlineMeetingAttendanceReportAttendanceRecord |
| GET | `/users/{id}/onlinemeetings/{id}/attendeereport` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOnlineMeetingAttendeeReport, Get-MgBetaUserOnlineMeetingAttendeeReport |
| GET | `/users/{id}/onlinemeetings/{id}/meetingattendancereport` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/onlinemeetings/{id}/recording` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserOnlineMeetingRecording |

## Data it exposes

- [attendanceRecord](https://learn.microsoft.com/graph/api/resources/attendancerecord?view=graph-rest-1.0)
- [meetingAttendanceReport](https://learn.microsoft.com/graph/api/resources/meetingattendancereport?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [virtualEvent](https://learn.microsoft.com/graph/api/resources/virtualevent?view=graph-rest-1.0)
- [virtualEventSession](https://learn.microsoft.com/graph/api/resources/virtualeventsession?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
