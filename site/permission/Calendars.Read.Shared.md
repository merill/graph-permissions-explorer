# Calendars.Read.Shared

> Allows the app to read events in all calendars that the user can access, including delegate and shared calendars.

Source: https://graphpermissions.merill.net/permission/Calendars.Read.Shared.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read user and shared calendars
- Description: Allows the app to read events in all calendars that the user can access, including delegate and shared calendars.
- ID: 2b9c4092-424d-4249-948d-b43879977640
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/calendargroups/{id}/calendars` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| GET | `/me/calendars` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| POST | `/me/findmeetinglocations` | beta | Delegated | Delegated |  | Find-MgBetaUserMeetingLocation |
| POST | `/me/findMeetingTimes` | v1.0, beta | Delegated | Delegated |  | Find-MgUserMeetingTime, Find-MgBetaUserMeetingTime |
| GET | `/users/{id}/calendargroups/{id}/calendars` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| GET | `/users/{id}/calendars` | v1.0, beta | Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| POST | `/users/{id}/findMeetingTimes` | v1.0, beta | Delegated | Delegated |  | Find-MgUserMeetingTime, Find-MgBetaUserMeetingTime |

## Data it exposes

- [attendeeBase](https://learn.microsoft.com/graph/api/resources/attendeebase?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [locationConstraint](https://learn.microsoft.com/graph/api/resources/locationconstraint?view=graph-rest-1.0)
- [meetingTimeSuggestion](https://learn.microsoft.com/graph/api/resources/meetingtimesuggestion?view=graph-rest-1.0)
- [meetingTimeSuggestionsResult](https://learn.microsoft.com/graph/api/resources/meetingtimesuggestionsresult?view=graph-rest-1.0)
- [timeConstraint](https://learn.microsoft.com/graph/api/resources/timeconstraint?view=graph-rest-1.0)
