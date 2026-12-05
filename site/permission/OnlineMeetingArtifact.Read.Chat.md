# OnlineMeetingArtifact.Read.Chat

> 

Source: https://graphpermissions.merill.net/permission/OnlineMeetingArtifact.Read.Chat.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/onlineMeetings/{id}/attendanceReports` | v1.0, beta | Application |  |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/me/onlineMeetings/{id}/attendanceReports/{id}` | v1.0, beta | Application |  |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/me/onlineMeetings/{id}/attendanceReports/{id}/attendanceRecords` | v1.0, beta | Application |  |  | Get-MgUserOnlineMeetingAttendanceReportAttendanceRecord, Get-MgBetaUserOnlineMeetingAttendanceReportAttendanceRecord |
| GET | `/solutions/virtualEvents/webinars/{id}/sessions/{id}/attendanceReports` | v1.0, beta | Application | Application |  | Get-MgVirtualEventWebinarSessionAttendanceReport, Get-MgBetaVirtualEventWebinarSessionAttendanceReport |
| GET | `/solutions/virtualEvents/webinars/{id}/sessions/{id}/attendanceReports/{id}` | v1.0, beta | Application | Application |  | Get-MgVirtualEventWebinarSessionAttendanceReport, Get-MgBetaVirtualEventWebinarSessionAttendanceReport |
| GET | `/solutions/virtualEvents/webinars/{id}/sessions/{id}/attendanceReports/{id}/attendanceRecords` | v1.0, beta | Application | Application |  | Get-MgVirtualEventWebinarSessionAttendanceReportAttendanceRecord, Get-MgBetaVirtualEventWebinarSessionAttendanceReportAttendanceRecord |
| GET | `/users/{id}/onlineMeetings/{id}/attendanceReports` | v1.0, beta | Application |  |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/users/{id}/onlineMeetings/{id}/attendanceReports/{id}` | v1.0, beta | Application |  |  | Get-MgUserOnlineMeetingAttendanceReport, Get-MgBetaUserOnlineMeetingAttendanceReport |
| GET | `/users/{id}/onlineMeetings/{id}/attendanceReports/{id}/attendanceRecords` | v1.0, beta | Application |  |  | Get-MgUserOnlineMeetingAttendanceReportAttendanceRecord, Get-MgBetaUserOnlineMeetingAttendanceReportAttendanceRecord |

## Data it exposes

- [attendanceRecord](https://learn.microsoft.com/graph/api/resources/attendancerecord?view=graph-rest-1.0)
- [meetingAttendanceReport](https://learn.microsoft.com/graph/api/resources/meetingattendancereport?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [virtualEvent](https://learn.microsoft.com/graph/api/resources/virtualevent?view=graph-rest-1.0)
- [virtualEventSession](https://learn.microsoft.com/graph/api/resources/virtualeventsession?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
