# Calendars.ReadWrite.Shared

> Allows the app to create, read, update and delete events in all calendars in the organization user has permissions to access. This includes delegate and shared calendars.

Source: https://graphpermissions.merill.net/permission/Calendars.ReadWrite.Shared.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write user and shared calendars
- Description: Allows the app to create, read, update and delete events in all calendars in the organization user has permissions to access. This includes delegate and shared calendars.
- ID: 12466101-c9b8-439a-8589-dd09ee67e8e9
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/findmeetinglocations` | beta | Delegated |  | Calendars.Read.Shared (Delegated) | Find-MgBetaUserMeetingLocation |
| POST | `/me/findMeetingTimes` | v1.0, beta | Delegated |  | Calendars.Read.Shared (Delegated) | Find-MgUserMeetingTime, Find-MgBetaUserMeetingTime |
| POST | `/users/{id}/findMeetingTimes` | v1.0, beta | Delegated |  | Calendars.Read.Shared (Delegated) | Find-MgUserMeetingTime, Find-MgBetaUserMeetingTime |

## Data it exposes

- [attendeeBase](https://learn.microsoft.com/graph/api/resources/attendeebase?view=graph-rest-1.0)
- [locationConstraint](https://learn.microsoft.com/graph/api/resources/locationconstraint?view=graph-rest-1.0)
- [meetingTimeSuggestion](https://learn.microsoft.com/graph/api/resources/meetingtimesuggestion?view=graph-rest-1.0)
- [meetingTimeSuggestionsResult](https://learn.microsoft.com/graph/api/resources/meetingtimesuggestionsresult?view=graph-rest-1.0)
- [timeConstraint](https://learn.microsoft.com/graph/api/resources/timeconstraint?view=graph-rest-1.0)
