# Calendars.ReadBasic

> Allows the app to read events in user calendars, except for properties such as body, attachments, and extensions.

Source: https://graphpermissions.merill.net/permission/Calendars.ReadBasic.html
Last changed: 2026-12-05 (14 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read basic details of user calendars
- Description: Allows the app to read events in user calendars, except for properties such as body, attachments, and extensions.
- ID: 662d75ba-a364-42ad-adee-f5f880ea4878
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (72)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/groups/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgGroupCalendar, Get-MgBetaGroupCalendar |
| GET | `/groups/{id}/calendar/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendar/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/calendar/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/groups/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application |  |  |
| GET | `/groups/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupEvent, Get-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupEventInstance, Get-MgBetaGroupEventInstance |
| GET | `/groups/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) | Get-MgGroupEventDelta, Get-MgBetaGroupEventDelta |
| GET | `/me/calendar` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| GET | `/me/calendar/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarView, Get-MgBetaUserCalendarView |
| GET | `/me/calendar/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| GET | `/me/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendar/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendar/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| POST | `/me/calendar/getSchedule` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendarGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/me/calendarGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/me/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| GET | `/me/calendargroups/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/me/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| GET | `/me/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/{id}/calendarview/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/me/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarEvent, Get-MgBetaUserCalendarEvent |
| GET | `/me/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/me/calendars/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) | Get-MgBetaUserCalendarDelta |
| GET | `/me/calendarView/delta?startDateTime={id}&endDateTime={id}` | v1.0 | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/me/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/me/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/me/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEventInstance, Get-MgBetaUserEventInstance |
| GET | `/me/events/delta` | beta | Application, Delegated | Delegated | Calendars.Read (Application) | Get-MgBetaUserEventDelta |
| GET | `/me/events/delta?startDateTime={id}` | beta | Application, Delegated | Delegated | Calendars.Read (Application) | Get-MgBetaUserEventDelta |
| GET | `/users/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| GET | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarView, Get-MgBetaUserCalendarView |
| GET | `/users/{id}/calendar/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| GET | `/users/{id}/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendar/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendar/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| POST | `/users/{id}/calendar/getSchedule` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendarGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/users/{id}/calendarGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/users/{id}/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/users/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| GET | `/users/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/{id}/calendarview/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/users/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarEvent, Get-MgBetaUserCalendarEvent |
| GET | `/users/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/users/{id}/calendars/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Application) | Get-MgBetaUserCalendarDelta |
| GET | `/users/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendarView/delta?startDateTime={id}&endDateTime={id}` | v1.0 | Application, Delegated |  | Calendars.Read (Application) |  |
| GET | `/users/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/users/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/users/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEventInstance, Get-MgBetaUserEventInstance |
| GET | `/users/{id}/events/delta` | beta | Application, Delegated | Delegated | Calendars.Read (Application) | Get-MgBetaUserEventDelta |
| GET | `/users/{id}/events/delta?startDateTime={id}` | beta | Application, Delegated | Delegated | Calendars.Read (Application) | Get-MgBetaUserEventDelta |
| GET | `/users/{id}/reminderView(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgViewUserReminder, Invoke-MgBetaViewUserReminder |
| PREFER: | `outlook.timezone="EasternStandardTime"` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [calendarPermission](https://learn.microsoft.com/graph/api/resources/calendarpermission?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [reminder](https://learn.microsoft.com/graph/api/resources/reminder?view=graph-rest-1.0)
- [scheduleInformation](https://learn.microsoft.com/graph/api/resources/scheduleinformation?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
