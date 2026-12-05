# MailboxSettings.ReadWrite

> Allows the app to create, read, update, and delete user's mailbox settings. Does not include permission to send mail.

Source: https://graphpermissions.merill.net/permission/MailboxSettings.ReadWrite.html
Last changed: 2026-12-05 (10 APIs added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all user mailbox settings
- Description: Allows the app to create, read, update, and delete user's mailbox settings without a signed-in user. Does not include permission to send mail.
- ID: 6931bccd-447a-43d1-b442-00a195474933
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write user mailbox settings
- Description: Allows the app to create, read, update, and delete user's mailbox settings. Does not include permission to send mail.
- ID: 818c620a-27a9-40bd-a6a5-d96f7d610b4b
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## Notes

Administrators can configure [application access policy](https://docs.microsoft.com/graph/auth-limit-mailbox-access) to limit app access to *specific* mailboxes and not to all the mailboxes in the organization, even if the app has been granted the *MailboxSettings.ReadWrite* application permission.

*MailboxSettings.ReadWrite* is valid valid for both Microsoft accounts and work or school accounts.

## APIs (36)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/mailboxSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailboxSetting, Get-MgBetaUserMailboxSetting |
| PATCH | `/me/mailboxSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMailboxSetting, Update-MgBetaUserMailboxSetting |
| GET | `/me/mailboxsettings/automaticrepliessetting` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/me/mailboxsettings/dateformat` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/me/mailboxsettings/delegatemeetingmessagedeliveryoptions` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/me/mailboxsettings/language` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/me/mailboxsettings/timeformat` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/me/mailboxsettings/timezone` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/me/mailboxsettings/userpurpose` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/me/mailboxsettings/workinghours` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| POST | `/me/mailFolders/inbox/messageRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/me/mailFolders/inbox/messageRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/me/mailFolders/inbox/messageRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/outlook/masterCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserOutlookMasterCategory, New-MgBetaUserOutlookMasterCategory |
| PATCH | `/me/outlook/masterCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserOutlookMasterCategory, Update-MgBetaUserOutlookMasterCategory |
| DELETE | `/me/outlook/masterCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserOutlookMasterCategory, Remove-MgBetaUserOutlookMasterCategory |
| GET | `/me/settings/workHoursAndLocations` | v1.0, beta | Delegated |  | MailboxSettings.Read (Delegated) | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| PATCH | `/me/settings/workHoursAndLocations` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSettingWorkHourAndLocation, Update-MgBetaUserSettingWorkHourAndLocation |
| GET | `/users/{id}/mailboxSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserMailboxSetting, Get-MgBetaUserMailboxSetting |
| PATCH | `/users/{id}/mailboxSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserMailboxSetting, Update-MgBetaUserMailboxSetting |
| GET | `/users/{id}/mailboxsettings/automaticrepliessetting` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/users/{id}/mailboxsettings/dateformat` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/users/{id}/mailboxsettings/delegatemeetingmessagedeliveryoptions` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/users/{id}/mailboxsettings/language` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/users/{id}/mailboxsettings/timeformat` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/users/{id}/mailboxsettings/timezone` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/users/{id}/mailboxsettings/userpurpose` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| GET | `/users/{id}/mailboxsettings/workinghours` | v1.0, beta | Application, Delegated |  | MailboxSettings.Read (Application) |  |
| POST | `/users/{id}/mailFolders/inbox/messageRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/mailFolders/inbox/messageRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/mailFolders/inbox/messageRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/outlook/masterCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserOutlookMasterCategory, New-MgBetaUserOutlookMasterCategory |
| PATCH | `/users/{id}/outlook/masterCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserOutlookMasterCategory, Update-MgBetaUserOutlookMasterCategory |
| DELETE | `/users/{id}/outlook/masterCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserOutlookMasterCategory, Remove-MgBetaUserOutlookMasterCategory |
| GET | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Delegated |  | MailboxSettings.Read (Delegated) | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| PATCH | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Delegated | Delegated |  | Update-MgUserSettingWorkHourAndLocation, Update-MgBetaUserSettingWorkHourAndLocation |

## Data it exposes

- [automaticRepliesSetting](https://learn.microsoft.com/graph/api/resources/automaticrepliessetting?view=graph-rest-1.0)
- [customTimeZone](https://learn.microsoft.com/graph/api/resources/customtimezone?view=graph-rest-1.0)
- [localeInfo](https://learn.microsoft.com/graph/api/resources/localeinfo?view=graph-rest-1.0)
- [mailboxSettings](https://learn.microsoft.com/graph/api/resources/mailboxsettings?view=graph-rest-1.0)
- [messageRule](https://learn.microsoft.com/graph/api/resources/messagerule?view=graph-rest-1.0)
- [messageRuleActions](https://learn.microsoft.com/graph/api/resources/messageruleactions?view=graph-rest-1.0)
- [messageRulePredicates](https://learn.microsoft.com/graph/api/resources/messagerulepredicates?view=graph-rest-1.0)
- [outlookCategory](https://learn.microsoft.com/graph/api/resources/outlookcategory?view=graph-rest-1.0)
- [workHoursAndLocationsSetting](https://learn.microsoft.com/graph/api/resources/workhoursandlocationssetting?view=graph-rest-1.0)
- [workingHours](https://learn.microsoft.com/graph/api/resources/workinghours?view=graph-rest-1.0)
