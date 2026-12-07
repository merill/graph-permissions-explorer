# Calendars.ReadWrite

> Allows the app to create, read, update, and delete events in user calendars.

Source: https://graphpermissions.merill.net/permission/Calendars.ReadWrite.html
Last changed: 2026-12-05 (31 APIs added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write calendars in all mailboxes
- Description: Allows the app to create, read, update, and delete events of all calendars without a signed-in user.
- ID: ef54d2bf-783f-4e0f-bca1-3210c0444d99
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Have full access to user calendars 
- Description: Allows the app to create, read, update, and delete events in user calendars.
- ID: 1ec239c2-d7c9-4623-a91a-a9775856bb36
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to specific mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *Calendars.ReadWrite* application permission.

## APIs (291)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/admin/exchange/mailboxes/{id}/folders` | v1.0, beta | Application, Delegated | Delegated | MailboxFolder.ReadWrite.All (Application) |  |
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  | Remove-MgBetaAdministrativeUnitExtension |
| POST | `/bookingbusinesses/{id}/getstaffavailability` | beta | Application | Application |  |  |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| POST | `/drive/items/{id}/children` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| GET | `/groups/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgGroupCalendar, Get-MgBetaGroupCalendar |
| PATCH | `/groups/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/calendar/calendarpermissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupCalendarPermission, Remove-MgBetaGroupCalendarPermission |
| GET | `/groups/{id}/calendar/events` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgGroupCalendarEvent, Get-MgBetaGroupCalendarEvent |
| POST | `/groups/{id}/calendar/events` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupCalendarEvent, New-MgBetaGroupCalendarEvent |
| PATCH | `/groups/{id}/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroupCalendarEvent, Update-MgBetaGroupCalendarEvent |
| DELETE | `/groups/{id}/calendar/events/{id}/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupCalendarEvent, Remove-MgBetaGroupCalendarEvent |
| POST | `/groups/{id}/calendar/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/groups/{id}/calendar/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/groups/{id}/calendar/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| POST | `/groups/{id}/calendar/permanentDelete` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaGroupCalendarPermanent |
| GET | `/groups/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  |  |  |
| POST | `/groups/{id}/calendarView/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/groups/{id}/conversations` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupConversation, New-MgBetaGroupConversation |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupConversationThreadPost, Invoke-MgBetaReplyGroupConversationThreadPost |
| POST | `/groups/{id}/conversations/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupConversationThread, Invoke-MgBetaReplyGroupConversationThread |
| POST | `/groups/{id}/events` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgGroupEvent, Update-MgBetaGroupEvent |
| DELETE | `/groups/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupEvent, Remove-MgBetaGroupEvent |
| POST | `/groups/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgGroupEventAttachment, New-MgBetaGroupEventAttachment |
| POST | `/groups/{id}/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgGroupEvent, Stop-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| POST | `/groups/{id}/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgGroupEventPermanent, Remove-MgBetaGroupEventPermanent |
| GET | `/groups/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) | Get-MgGroupEventDelta, Get-MgBetaGroupEventDelta |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| POST | `/groups/{id}/threads` | v1.0, beta | Application, Delegated | Delegated |  | New-MgGroupThread, New-MgBetaGroupThread |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| POST | `/groups/{id}/threads/{id}/reply` | v1.0, beta | Application, Delegated | Delegated |  | Invoke-MgReplyGroupThread, Invoke-MgBetaReplyGroupThread |
| GET | `/me/calendar` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| PATCH | `/me/calendar` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/me/calendar/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendarView, Get-MgBetaUserCalendarView |
| GET | `/me/calendar/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| POST | `/me/calendar/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserDefaultCalendarEvent, New-MgBetaUserDefaultCalendarEvent |
| PATCH | `/me/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/attachments` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/calendar/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/me/calendar/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendar/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendar/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| POST | `/me/calendar/getSchedule` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| POST | `/me/calendar/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserCalendarPermanent, Remove-MgBetaUserCalendarPermanent |
| GET | `/me/calendarGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| POST | `/me/calendarGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendarGroup, New-MgBetaUserCalendarGroup |
| PATCH | `/me/calendarGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserCalendarGroup, Update-MgBetaUserCalendarGroup |
| DELETE | `/me/calendarGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserCalendarGroup, Remove-MgBetaUserCalendarGroup |
| GET | `/me/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| POST | `/me/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendarGroupCalendar, New-MgBetaUserCalendarGroupCalendar |
| DELETE | `/me/calendargroups/{id}/calendars/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| PATCH | `/me/calendarGroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/calendarGroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendargroups/{id}/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendargroups/{id}/calendars/{id}/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendarGroups/{id}/calendars/{id}/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendargroups/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| GET | `/me/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| POST | `/me/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| DELETE | `/me/calendars/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/me/calendars/{id}/calendarview/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| GET | `/me/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarEvent, Get-MgBetaUserCalendarEvent |
| POST | `/me/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendarEvent, New-MgBetaUserCalendarEvent |
| PATCH | `/me/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/calendars/{id}/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| GET | `/me/calendars/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) | Get-MgBetaUserCalendarDelta |
| GET | `/me/calendarView/delta?startDateTime={id}&endDateTime={id}` | v1.0 | Application, Delegated |  | Calendars.Read (Delegated) |  |
| POST | `/me/contactFolders` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/me/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| GET | `/me/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEvent, Get-MgBetaUserEvent |
| POST | `/me/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| PATCH | `/me/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserEvent, Update-MgBetaUserEvent |
| DELETE | `/me/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserEvent, Remove-MgBetaUserEvent |
| POST | `/me/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAcceptUserEvent, Invoke-MgBetaAcceptUserEvent |
| POST | `/me/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserEventAttachment, New-MgBetaUserEventAttachment |
| DELETE | `/me/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| POST | `/me/events/{id}/attachments/createUploadSession` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserEventAttachmentUploadSession, New-MgBetaUserEventAttachmentUploadSession |
| POST | `/me/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgUserEvent, Stop-MgBetaUserEvent |
| POST | `/me/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDeclineUserEvent, Invoke-MgBetaDeclineUserEvent |
| POST | `/me/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDismissUserEventReminder, Invoke-MgBetaDismissUserEventReminder |
| POST | `/me/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserEventPermanent, Remove-MgBetaUserEventPermanent |
| POST | `/me/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgSnoozeUserEventReminder, Invoke-MgBetaSnoozeUserEventReminder |
| POST | `/me/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAcceptUserEventTentatively, Invoke-MgBetaAcceptUserEventTentatively |
| GET | `/me/events/delta` | beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgBetaUserEventDelta |
| GET | `/me/events/delta?startDateTime={id}` | beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgBetaUserEventDelta |
| DELETE | `/me/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserExtension |
| POST | `/me/mailFolders` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/me/mailFolders/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolderMessage, New-MgBetaUserMailFolderMessage |
| POST | `/me/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| POST | `/me/messages/{id}/attachments/createuploadsession` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageAttachmentUploadSession, New-MgBetaUserMessageAttachmentUploadSession |
| POST | `/me/notes` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/me/outlook/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/me/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/me/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/me/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/me/outlook/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| GET | `/me/settings/workHoursAndLocations` | v1.0, beta | Delegated |  | MailboxSettings.Read (Delegated) | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| PATCH | `/me/settings/workHoursAndLocations` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSettingWorkHourAndLocation, Update-MgBetaUserSettingWorkHourAndLocation |
| POST | `/me/settings/workHoursAndLocations/occurrences` | v1.0, beta | Delegated | Delegated |  | New-MgUserSettingWorkHourAndLocationOccurrence, New-MgBetaUserSettingWorkHourAndLocationOccurrence |
| PUT | `/me/settings/workHoursAndLocations/occurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Set-MgUserSettingWorkHourAndLocationOccurrence, Set-MgBetaUserSettingWorkHourAndLocationOccurrence |
| DELETE | `/me/settings/workHoursAndLocations/occurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserSettingWorkHourAndLocationOccurrence, Remove-MgBetaUserSettingWorkHourAndLocationOccurrence |
| POST | `/me/settings/workHoursAndLocations/occurrences/setCurrentLocation` | v1.0, beta | Delegated | Delegated |  | Set-MgUserSettingWorkHourAndLocationOccurrenceCurrentLocation, Set-MgBetaUserSettingWorkHourAndLocationOccurrenceCurrentLocation |
| GET | `/me/settings/workHoursAndLocations/occurrencesView(startDateTime='{id}',endDateTime='{id}')` | v1.0, beta | Delegated |  | Calendars.Read (Delegated) | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/me/settings/workHoursAndLocations/recurrences` | v1.0, beta | Delegated |  | Calendars.Read (Delegated) | Get-MgUserSettingWorkHourAndLocationRecurrence, Get-MgBetaUserSettingWorkHourAndLocationRecurrence |
| POST | `/me/settings/workHoursAndLocations/recurrences` | v1.0, beta | Delegated | Delegated |  | New-MgUserSettingWorkHourAndLocationRecurrence, New-MgBetaUserSettingWorkHourAndLocationRecurrence |
| PUT | `/me/settings/workHoursAndLocations/recurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Set-MgUserSettingWorkHourAndLocationRecurrence, Set-MgBetaUserSettingWorkHourAndLocationRecurrence |
| DELETE | `/me/settings/workHoursAndLocations/recurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserSettingWorkHourAndLocationRecurrence, Remove-MgBetaUserSettingWorkHourAndLocationRecurrence |
| POST | `/me/todo/lists` | v1.0 | Application, Delegated | Delegated |  | New-MgUserTodoList |
| POST | `/me/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoList |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserTodoListExtension |
| POST | `/me/todo/lists/{id}/tasks` | v1.0 | Application, Delegated | Delegated |  | New-MgUserTodoListTask |
| POST | `/me/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| POST | `/places/{id}/checkIns` | v1.0, beta | Delegated | Delegated |  | New-MgPlaceCheck, New-MgBetaPlaceCheck |
| GET | `/places/{id}/checkIns/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgPlaceCheck, Get-MgBetaPlaceCheck |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/solutions/bookingBusinesses/{id}/getStaffAvailability` | v1.0, beta | Application |  | Bookings.Read.All (Application) | Get-MgBookingBusinessStaffAvailability, Get-MgBetaBookingBusinessStaffAvailability |
| GET | `/users/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserDefaultCalendar, Get-MgBetaUserDefaultCalendar |
| PATCH | `/users/{id}/calendar` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| POST | `/users/{id}/calendar/calendarPermissions` | v1.0, beta | Application, Delegated | Delegated |  | New-MgUserCalendarPermission, New-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgUserCalendarPermission, Get-MgBetaUserCalendarPermission |
| PATCH | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserCalendarPermission, Update-MgBetaUserCalendarPermission |
| DELETE | `/users/{id}/calendar/calendarPermissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserCalendarPermission, Remove-MgBetaUserCalendarPermission |
| GET | `/users/{id}/calendar/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) | Get-MgUserCalendarView, Get-MgBetaUserCalendarView |
| GET | `/users/{id}/calendar/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserDefaultCalendarEvent, Get-MgBetaUserDefaultCalendarEvent |
| POST | `/users/{id}/calendar/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserDefaultCalendarEvent, New-MgBetaUserDefaultCalendarEvent |
| PATCH | `/users/{id}/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/calendar/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/attachments` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/calendar/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendar/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendar/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| POST | `/users/{id}/calendar/getSchedule` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| POST | `/users/{id}/calendar/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserCalendarPermanent, Remove-MgBetaUserCalendarPermanent |
| GET | `/users/{id}/calendarGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroup, Get-MgBetaUserCalendarGroup |
| POST | `/users/{id}/calendarGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendarGroup, New-MgBetaUserCalendarGroup |
| PATCH | `/users/{id}/calendarGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserCalendarGroup, Update-MgBetaUserCalendarGroup |
| DELETE | `/users/{id}/calendarGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserCalendarGroup, Remove-MgBetaUserCalendarGroup |
| GET | `/users/{id}/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarGroupCalendar, Get-MgBetaUserCalendarGroupCalendar |
| POST | `/users/{id}/calendargroups/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendarGroupCalendar, New-MgBetaUserCalendarGroupCalendar |
| DELETE | `/users/{id}/calendargroups/{id}/calendars/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| PATCH | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendargroups/{id}/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendargroups/{id}/calendars/{id}/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendarGroups/{id}/calendars/{id}/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendargroups/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| GET | `/users/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendar, Get-MgBetaUserCalendar |
| POST | `/users/{id}/calendars` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendar, New-MgBetaUserCalendar |
| DELETE | `/users/{id}/calendars/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/{id}/calendarview` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| GET | `/users/{id}/calendars/{id}/calendarview/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| GET | `/users/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserCalendarEvent, Get-MgBetaUserCalendarEvent |
| POST | `/users/{id}/calendars/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserCalendarEvent, New-MgBetaUserCalendarEvent |
| PATCH | `/users/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/calendars/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/calendars/{id}/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/{id}/events/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) |  |
| POST | `/users/{id}/calendars/{id}/permanentDelete` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendars/delta` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) | Get-MgBetaUserCalendarDelta |
| POST | `/users/{id}/calendars/permanentDelete` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendarView?startDateTime={id}&endDateTime={id}` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |
| POST | `/users/{id}/calendarView/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/calendarView/delta?startDateTime={id}&endDateTime={id}` | v1.0 | Application, Delegated |  | Calendars.Read (Delegated) |  |
| POST | `/users/{id}/contactFolders` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContactFolder, New-MgBetaUserContactFolder |
| POST | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| GET | `/users/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserEvent, Get-MgBetaUserEvent |
| POST | `/users/{id}/events` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserEvent, New-MgBetaUserEvent |
| PATCH | `/users/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserEvent, Update-MgBetaUserEvent |
| DELETE | `/users/{id}/events/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserEvent, Remove-MgBetaUserEvent |
| POST | `/users/{id}/events/{id}/accept` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAcceptUserEvent, Invoke-MgBetaAcceptUserEvent |
| POST | `/users/{id}/events/{id}/attachments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserEventAttachment, New-MgBetaUserEventAttachment |
| DELETE | `/users/{id}/events/{id}/attachments/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserEventAttachment, Remove-MgBetaUserEventAttachment |
| POST | `/users/{id}/events/{id}/attachments/createUploadSession` | v1.0 | Application, Delegated | Application, Delegated |  | New-MgUserEventAttachmentUploadSession |
| DELETE | `/users/{id}/events/{id}/calendar/calendarpermissions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/events/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgUserEvent, Stop-MgBetaUserEvent |
| POST | `/users/{id}/events/{id}/decline` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDeclineUserEvent, Invoke-MgBetaDeclineUserEvent |
| POST | `/users/{id}/events/{id}/dismissReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDismissUserEventReminder, Invoke-MgBetaDismissUserEventReminder |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| POST | `/users/{id}/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserEventPermanent, Remove-MgBetaUserEventPermanent |
| POST | `/users/{id}/events/{id}/snoozeReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgSnoozeUserEventReminder, Invoke-MgBetaSnoozeUserEventReminder |
| POST | `/users/{id}/events/{id}/tentativelyAccept` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAcceptUserEventTentatively, Invoke-MgBetaAcceptUserEventTentatively |
| GET | `/users/{id}/events/delta` | beta | Application, Delegated |  | Calendars.Read (Delegated) | Get-MgBetaUserEventDelta |
| GET | `/users/{id}/events/delta?startDateTime={id}` | beta | Application, Delegated |  | Calendars.Read (Delegated) | Get-MgBetaUserEventDelta |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/mailFolders` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMailFolder, New-MgBetaUserMailFolder |
| POST | `/users/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| POST | `/users/{id}/messages/{id}/attachments/createuploadsession` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserMessageAttachmentUploadSession, New-MgBetaUserMessageAttachmentUploadSession |
| POST | `/users/{id}/messages/{id}/event/calendar/calendarView/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/messages/{id}/event/calendar/events/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/messages/{id}/event/exceptionOccurrences/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/messages/{id}/event/instances/{id}/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/messages/{id}/event/permanentDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Application, Delegated | Delegated | ShortNotes.ReadWrite.All (Application) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/outlook/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolder |
| POST | `/users/{id}/outlook/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskFolderTask |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolder |
| POST | `/users/{id}/outlook/taskGroups/{id}/taskFolders/{id}/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTaskGroupTaskFolderTask |
| POST | `/users/{id}/outlook/tasks` | beta | Application, Delegated | Delegated |  | New-MgBetaUserOutlookTask |
| GET | `/users/{id}/reminderView(startDateTime={id},endDateTime={id})` | v1.0, beta | Application, Delegated |  | Calendars.Read (Delegated) | Invoke-MgViewUserReminder, Invoke-MgBetaViewUserReminder |
| GET | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Delegated |  | MailboxSettings.Read (Delegated) | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| PATCH | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSettingWorkHourAndLocation, Update-MgBetaUserSettingWorkHourAndLocation |
| POST | `/users/{id}/settings/workHoursAndLocations/occurrences` | v1.0, beta | Delegated | Delegated |  | New-MgUserSettingWorkHourAndLocationOccurrence, New-MgBetaUserSettingWorkHourAndLocationOccurrence |
| PUT | `/users/{id}/settings/workHoursAndLocations/occurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Set-MgUserSettingWorkHourAndLocationOccurrence, Set-MgBetaUserSettingWorkHourAndLocationOccurrence |
| DELETE | `/users/{id}/settings/workHoursAndLocations/occurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserSettingWorkHourAndLocationOccurrence, Remove-MgBetaUserSettingWorkHourAndLocationOccurrence |
| POST | `/users/{id}/settings/workHoursAndLocations/occurrences/setCurrentLocation` | v1.0, beta | Delegated | Delegated |  | Set-MgUserSettingWorkHourAndLocationOccurrenceCurrentLocation, Set-MgBetaUserSettingWorkHourAndLocationOccurrenceCurrentLocation |
| GET | `/users/{id}/settings/workHoursAndLocations/occurrencesView(startDateTime={id},endDateTime={id})` | v1.0, beta | Delegated |  | Calendars.Read (Delegated) | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/users/{id}/settings/workHoursAndLocations/recurrences` | v1.0, beta | Delegated |  | Calendars.Read (Delegated) | Get-MgUserSettingWorkHourAndLocationRecurrence, Get-MgBetaUserSettingWorkHourAndLocationRecurrence |
| POST | `/users/{id}/settings/workHoursAndLocations/recurrences` | v1.0, beta | Delegated | Delegated |  | New-MgUserSettingWorkHourAndLocationRecurrence, New-MgBetaUserSettingWorkHourAndLocationRecurrence |
| PUT | `/users/{id}/settings/workHoursAndLocations/recurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Set-MgUserSettingWorkHourAndLocationRecurrence, Set-MgBetaUserSettingWorkHourAndLocationRecurrence |
| DELETE | `/users/{id}/settings/workHoursAndLocations/recurrences/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserSettingWorkHourAndLocationRecurrence, Remove-MgBetaUserSettingWorkHourAndLocationRecurrence |
| POST | `/users/{id}/tasks/lists` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Application, Delegated | Delegated |  |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated |  |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Application, Delegated | Delegated |  | New-MgUserTodoList, New-MgBetaUserTodoList |
| POST | `/users/{id}/todo/lists?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application, Delegated | Delegated |  | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| POST | `/users/{id}/todo/lists/{id}/tasks?$expand=singleValueExtendedProperties($filter=ideq'{id}')` | beta | Application, Delegated | Delegated |  | New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |
| PREFER: | `outlook.timezone="EasternStandardTime"` | v1.0, beta | Application, Delegated |  | Calendars.ReadBasic (Delegated) |  |

## Data it exposes

- [attachment](https://learn.microsoft.com/graph/api/resources/attachment?view=graph-rest-1.0)
- [attachmentItem](https://learn.microsoft.com/graph/api/resources/attachmentitem?view=graph-rest-1.0)
- [attendee](https://learn.microsoft.com/graph/api/resources/attendee?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [bookingAppointment](https://learn.microsoft.com/graph/api/resources/bookingappointment?view=graph-rest-1.0)
- [bookingStaffMember](https://learn.microsoft.com/graph/api/resources/bookingstaffmember?view=graph-rest-1.0)
- [calendar](https://learn.microsoft.com/graph/api/resources/calendar?view=graph-rest-1.0)
- [calendarGroup](https://learn.microsoft.com/graph/api/resources/calendargroup?view=graph-rest-1.0)
- [calendarPermission](https://learn.microsoft.com/graph/api/resources/calendarpermission?view=graph-rest-1.0)
- [checkInClaim](https://learn.microsoft.com/graph/api/resources/checkinclaim?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contactFolder](https://learn.microsoft.com/graph/api/resources/contactfolder?view=graph-rest-1.0)
- [conversation](https://learn.microsoft.com/graph/api/resources/conversation?view=graph-rest-1.0)
- [conversationThread](https://learn.microsoft.com/graph/api/resources/conversationthread?view=graph-rest-1.0)
- [dateTimeTimeZone](https://learn.microsoft.com/graph/api/resources/datetimetimezone?view=graph-rest-1.0)
- [desk](https://learn.microsoft.com/graph/api/resources/desk?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [extended-properties-overview](https://learn.microsoft.com/graph/api/resources/extended-properties-overview?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [Location](https://learn.microsoft.com/graph/api/resources/location?view=graph-rest-1.0)
- [mailboxFolder](https://learn.microsoft.com/graph/api/resources/mailboxfolder?view=graph-rest-1.0)
- [mailFolder](https://learn.microsoft.com/graph/api/resources/mailfolder?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [multiValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/multivaluelegacyextendedproperty?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [outlooktask](https://learn.microsoft.com/graph/api/resources/outlooktask?view=graph-rest-1.0)
- [outlooktaskfolder](https://learn.microsoft.com/graph/api/resources/outlooktaskfolder?view=graph-rest-1.0)
- [patternedRecurrence](https://learn.microsoft.com/graph/api/resources/patternedrecurrence?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [reminder](https://learn.microsoft.com/graph/api/resources/reminder?view=graph-rest-1.0)
- [room](https://learn.microsoft.com/graph/api/resources/room?view=graph-rest-1.0)
- [scheduleInformation](https://learn.microsoft.com/graph/api/resources/scheduleinformation?view=graph-rest-1.0)
- [singleValueLegacyExtendedProperty](https://learn.microsoft.com/graph/api/resources/singlevaluelegacyextendedproperty?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [staffAvailabilityItem](https://learn.microsoft.com/graph/api/resources/staffavailabilityitem?view=graph-rest-1.0)
- [timeSlot](https://learn.microsoft.com/graph/api/resources/timeslot?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [uploadSession](https://learn.microsoft.com/graph/api/resources/uploadsession?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [workHoursAndLocationsSetting](https://learn.microsoft.com/graph/api/resources/workhoursandlocationssetting?view=graph-rest-1.0)
- [workPlanOccurrence](https://learn.microsoft.com/graph/api/resources/workplanoccurrence?view=graph-rest-1.0)
- [workPlanRecurrence](https://learn.microsoft.com/graph/api/resources/workplanrecurrence?view=graph-rest-1.0)
- [workspace](https://learn.microsoft.com/graph/api/resources/workspace?view=graph-rest-1.0)
