# MailboxSettings.Read

> Allows the app to the read user's mailbox settings. Does not include permission to send mail.

Source: https://graphpermissions.merill.net/permission/MailboxSettings.Read.html
Last changed: 2026-12-05 (9 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all user mailbox settings
- Description: Allows the app to read user's mailbox settings without a signed-in user. Does not include permission to send mail.
- ID: 40f97065-369a-49f4-947c-6a255697ae91
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read user mailbox settings
- Description: Allows the app to the read user's mailbox settings. Does not include permission to send mail.
- ID: 87f447af-9fa4-4c32-9dfa-4a57a73d18ce
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to *specific* mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *MailboxSettings.Read* application permission.

*MailboxSettings.Read* is valid valid for both Microsoft accounts and work or school accounts.

## APIs (28)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/mailboxSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailboxSetting, Get-MgBetaUserMailboxSetting |
| GET | `/me/mailboxsettings/automaticrepliessetting` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailboxsettings/dateformat` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailboxsettings/delegatemeetingmessagedeliveryoptions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailboxsettings/language` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailboxsettings/timeformat` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailboxsettings/timezone` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailboxsettings/userpurpose` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailboxsettings/workinghours` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailFolders/inbox/messageRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/mailFolders/inbox/messageRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/outlook/masterCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOutlookMasterCategory, Get-MgBetaUserOutlookMasterCategory |
| GET | `/me/outlook/masterCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOutlookMasterCategory, Get-MgBetaUserOutlookMasterCategory |
| GET | `/me/settings/workHoursAndLocations` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| GET | `/users/{id}/mailboxSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailboxSetting, Get-MgBetaUserMailboxSetting |
| GET | `/users/{id}/mailboxsettings/automaticrepliessetting` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailboxsettings/dateformat` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailboxsettings/delegatemeetingmessagedeliveryoptions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailboxsettings/language` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailboxsettings/timeformat` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailboxsettings/timezone` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailboxsettings/userpurpose` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailboxsettings/workinghours` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailFolders/inbox/messageRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/mailFolders/inbox/messageRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/outlook/masterCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOutlookMasterCategory, Get-MgBetaUserOutlookMasterCategory |
| GET | `/users/{id}/outlook/masterCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserOutlookMasterCategory, Get-MgBetaUserOutlookMasterCategory |
| GET | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Delegated | Delegated |  | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |

## Data it exposes

- [automaticRepliesSetting](https://learn.microsoft.com/graph/api/resources/automaticrepliessetting?view=graph-rest-1.0)
- [customTimeZone](https://learn.microsoft.com/graph/api/resources/customtimezone?view=graph-rest-1.0)
- [localeInfo](https://learn.microsoft.com/graph/api/resources/localeinfo?view=graph-rest-1.0)
- [mailboxSettings](https://learn.microsoft.com/graph/api/resources/mailboxsettings?view=graph-rest-1.0)
- [messageRule](https://learn.microsoft.com/graph/api/resources/messagerule?view=graph-rest-1.0)
- [outlookCategory](https://learn.microsoft.com/graph/api/resources/outlookcategory?view=graph-rest-1.0)
- [workHoursAndLocationsSetting](https://learn.microsoft.com/graph/api/resources/workhoursandlocationssetting?view=graph-rest-1.0)
- [workingHours](https://learn.microsoft.com/graph/api/resources/workinghours?view=graph-rest-1.0)
