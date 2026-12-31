# Calendars.Read

> Allows the app to read events in user calendars.

Source: https://graphpermissions.merill.net/permission/Calendars.Read.html
Last changed: 2026-12-05 (19 APIs added)
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Read calendars in all mailboxes
- Description: Allows the app to read events of all calendars without a signed-in user.
- ID: 798ee544-9d2d-430c-a058-570e29e34338
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read user calendars 
- Description: Allows the app to read events in user calendars.
- ID: 465a38f9-76ea-45b9-9f34-9e8b0d4b0b42
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to *specific* mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *Calendars.Read* application permission.

## APIs (136)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgBetaAdministrativeUnitExtension |
| POST | `/bookingbusinesses/{id}/getstaffavailability` | beta | Application |  | Calendars.ReadWrite (Application) |  |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.Read (Application) |  |
| GET | `/groups/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgGroupCalendar, Get-MgBetaGroupCalendar |
| GET | `/groups/{id}/calendar/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendar/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| GET | `/groups/{id}/calendar/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/groups/{id}/calendar/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/calendar/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/groups/{id}/calendar/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application) |  |
| GET | `/groups/{id}/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgGroupEvent, Get-MgBetaGroupEvent |
| GET | `/groups/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupEventAttachment, Get-MgBetaGroupEventAttachment |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| POST | `/groups/{id}/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardGroupEvent, Invoke-MgBetaForwardGroupEvent |
| GET | `/groups/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgGroupEventInstance, Get-MgBetaGroupEventInstance |
| GET | `/groups/{id}/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgGroupEventDelta, Get-MgBetaGroupEventDelta |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/me/calendar` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| GET | `/me/calendar/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarView, Get-MgBetaUserCalendarView |
| GET | `/me/calendar/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| GET | `/me/calendar/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendar/events/{id}/attachments` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendar/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendar/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/getSchedule` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendarGroups` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/me/calendarGroups/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/me/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| GET | `/me/calendargroups/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| GET | `/me/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendars/{id}/calendarview/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/{id}/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarEvent, Get-MgBetaUserCalendarEvent |
| GET | `/me/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserCalendarDelta |
| GET | `/me/calendarView/delta?startDateTime={id}&endDateTime={id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/me/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/me/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/me/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/me/events/{id}/attachments/{id}/$value` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) |  |
| POST | `/me/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardUserEvent, Invoke-MgBetaForwardUserEvent |
| GET | `/me/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserEventInstance, Get-MgBetaUserEventInstance |
| GET | `/me/events/delta` | beta | Application, Delegated | Application | Calendars.ReadBasic (Delegated) | Get-MgBetaUserEventDelta |
| GET | `/me/events/delta?startDateTime={id}` | beta | Application, Delegated | Application | Calendars.ReadBasic (Delegated) | Get-MgBetaUserEventDelta |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/mailFolders/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMailFolderMessage, Get-MgBetaUserMailFolderMessage |
| GET | `/me/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/me/settings/workHoursAndLocations` | v1.0, beta | Delegated |  | MailboxSettings.Read (Delegated) | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| GET | `/me/settings/workHoursAndLocations/occurrencesView(startDateTime='{id}',endDateTime='{id}')` | v1.0, beta | Delegated | Delegated |  | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/me/settings/workHoursAndLocations/recurrences` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWorkHourAndLocationRecurrence, Get-MgBetaUserSettingWorkHourAndLocationRecurrence |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| POST | `/search/query` | v1.0, beta | Delegated |  | Mail.Read (Delegated) | Invoke-MgQuerySearch, Invoke-MgBetaQuerySearch |
| GET | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Files.Read.All (Application) |  |
| POST | `/solutions/bookingBusinesses/{id}/getStaffAvailability` | v1.0, beta | Application |  | Bookings.Read.All (Application) | Get-MgBookingBusinessStaffAvailability, Get-MgBetaBookingBusinessStaffAvailability |
| GET | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| POST | `/subscriptions` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | New-MgSubscription, New-MgBetaSubscription |
| GET | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscription, Get-MgBetaSubscription |
| PATCH | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Update-MgSubscription, Update-MgBetaSubscription |
| DELETE | `/subscriptions/{id}` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Remove-MgSubscription, Remove-MgBetaSubscription |
| POST | `/subscriptions/{id}/reauthorize` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Invoke-MgReauthorizeSubscription, Invoke-MgBetaReauthorizeSubscription |
| GET | `/subscriptions/getVapidPublicKey` | v1.0, beta | Application, Delegated | Delegated | ChatMember.Read.Chat (Application) | Get-MgSubscriptionVapidPublicKey, Get-MgBetaSubscriptionVapidPublicKey |
| GET | `/users/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| GET | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| POST | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserCalendarPermission, New-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarView, Get-MgBetaUserCalendarView |
| GET | `/users/{id}/calendar/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| GET | `/users/{id}/calendar/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendar/events/{id}/attachments` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendar/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendar/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/getSchedule` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendarGroups` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/users/{id}/calendarGroups/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| GET | `/users/{id}/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| GET | `/users/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendars/{id}/calendarview/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserCalendarEvent, Get-MgBetaUserCalendarEvent |
| GET | `/users/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserCalendarDelta |
| GET | `/users/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendarView/delta?startDateTime={id}&endDateTime={id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/users/{id}/events/{id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserEvent, Get-MgBetaUserEvent |
| GET | `/users/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserEventAttachment, Get-MgBetaUserEventAttachment |
| GET | `/users/{id}/events/{id}/attachments/{id}/$value` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) |  |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| POST | `/users/{id}/events/{id}/forward` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForwardUserEvent, Invoke-MgBetaForwardUserEvent |
| GET | `/users/{id}/events/{id}/instances?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserEventInstance, Get-MgBetaUserEventInstance |
| GET | `/users/{id}/events/delta` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserEventDelta |
| GET | `/users/{id}/events/delta?startDateTime={id}` | beta | Application, Delegated | Application | Calendars.ReadBasic (Delegated) | Get-MgBetaUserEventDelta |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserExtension, Get-MgBetaUserExtension |
| GET | `/users/{id}/messages/{id}?$expand=multiValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessage, Get-MgBetaUserMessage |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) |  |
| GET | `/users/{id}/reminderView(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgViewUserReminder, Invoke-MgBetaViewUserReminder |
| GET | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Delegated |  | MailboxSettings.Read (Delegated) | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| GET | `/users/{id}/settings/workHoursAndLocations/occurrencesView(startDateTime={id},endDateTime={id})` | v1.0, beta | Delegated | Delegated |  | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/users/{id}/settings/workHoursAndLocations/recurrences` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWorkHourAndLocationRecurrence, Get-MgBetaUserSettingWorkHourAndLocationRecurrence |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.Read (Application) |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.Read (Application) |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.Read (Application) | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |
| PREFER: | `outlook.timezone="EasternStandardTime"` | v1.0, beta | Application, Delegated |  | Calendars.ReadWrite (Application), Calendars.ReadBasic (Delegated) |  |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [bookingAppointment](https://learn.microsoft.com/graph/api/resources/bookingappointment?view=graph-rest-1.0)
- [bookingStaffMember](https://learn.microsoft.com/graph/api/resources/bookingstaffmember?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [calendarPermission](https://learn.microsoft.com/graph/api/resources/calendarpermission?view=graph-rest-1.0)
- [callRecording](https://learn.microsoft.com/graph/api/resources/callrecording?view=graph-rest-1.0)
- [callRecord](https://learn.microsoft.com/graph/api/resources/callrecords-callrecord?view=graph-rest-1.0)
- [callTranscript](https://learn.microsoft.com/graph/api/resources/calltranscript?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [eventMessage](https://learn.microsoft.com/graph/api/resources/eventmessage?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [fileAttachment](https://learn.microsoft.com/graph/api/resources/fileattachment?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [itemAttachment](https://learn.microsoft.com/graph/api/resources/itemattachment?view=graph-rest-1.0)
- [List](https://learn.microsoft.com/graph/api/resources/list?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailboxItem](https://learn.microsoft.com/graph/api/resources/mailboxitem?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [offerShiftRequest](https://learn.microsoft.com/graph/api/resources/offershiftrequest?view=graph-rest-1.0)
- [onlineMeeting](https://learn.microsoft.com/graph/api/resources/onlinemeeting?view=graph-rest-1.0)
- [openShiftChangeRequest](https://learn.microsoft.com/graph/api/resources/openshiftchangerequest?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [printer](https://learn.microsoft.com/graph/api/resources/printer?view=graph-rest-1.0)
- [printTaskDefinition](https://learn.microsoft.com/graph/api/resources/printtaskdefinition?view=graph-rest-1.0)
- [pullPrintPrinter](https://learn.microsoft.com/graph/api/resources/pullprintprinter?view=graph-rest-1.0)
- [recipient](https://learn.microsoft.com/graph/api/resources/recipient?view=graph-rest-1.0)
- [referenceAttachment](https://learn.microsoft.com/graph/api/resources/referenceattachment?view=graph-rest-1.0)
- [reminder](https://learn.microsoft.com/graph/api/resources/reminder?view=graph-rest-1.0)
- [scheduleInformation](https://learn.microsoft.com/graph/api/resources/scheduleinformation?view=graph-rest-1.0)
- [search-api-overview](https://learn.microsoft.com/graph/api/resources/search-api-overview?view=graph-rest-1.0)
- [searchHit](https://learn.microsoft.com/graph/api/resources/searchhit?view=graph-rest-1.0)
- [searchRequest](https://learn.microsoft.com/graph/api/resources/searchrequest?view=graph-rest-1.0)
- [searchResponse](https://learn.microsoft.com/graph/api/resources/searchresponse?view=graph-rest-1.0)
- [shift](https://learn.microsoft.com/graph/api/resources/shift?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [staffAvailabilityItem](https://learn.microsoft.com/graph/api/resources/staffavailabilityitem?view=graph-rest-1.0)
- [subscription](https://learn.microsoft.com/graph/api/resources/subscription?view=graph-rest-1.0)
- [swapShiftsChangeRequest](https://learn.microsoft.com/graph/api/resources/swapshiftschangerequest?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [timeOffRequest](https://learn.microsoft.com/graph/api/resources/timeoffrequest?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [virtualEventTownhall](https://learn.microsoft.com/graph/api/resources/virtualeventtownhall?view=graph-rest-1.0)
- [virtualEventWebinar](https://learn.microsoft.com/graph/api/resources/virtualeventwebinar?view=graph-rest-1.0)
- [workHoursAndLocationsSetting](https://learn.microsoft.com/graph/api/resources/workhoursandlocationssetting?view=graph-rest-1.0)
- [workPlanOccurrence](https://learn.microsoft.com/graph/api/resources/workplanoccurrence?view=graph-rest-1.0)
- [workPlanRecurrence](https://learn.microsoft.com/graph/api/resources/workplanrecurrence?view=graph-rest-1.0)
