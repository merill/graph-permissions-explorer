# Calendars.ReadWrite.All

> Allows the app to read, create, update, and delete work hours and locations settings, recurrences, and occurrences for all users in the organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Calendars.ReadWrite.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all users' work hours and locations
- Description: Allows the app to read, create, update, and delete work hours and locations settings, recurrences, and occurrences for all users in the organization, without a signed-in user.
- ID: d91697b0-a708-4c11-a712-8fb2dc081aa2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/settings/workHoursAndLocations/occurrencesView(startDateTime='{id}',endDateTime='{id}')` | v1.0, beta | Application |  | Calendars.Read.All (Application) | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Application |  | Calendars.Read.All (Application) | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| PATCH | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Application | Application |  | Update-MgUserSettingWorkHourAndLocation, Update-MgBetaUserSettingWorkHourAndLocation |
| POST | `/users/{id}/settings/workHoursAndLocations/occurrences` | v1.0, beta | Application | Application |  | New-MgUserSettingWorkHourAndLocationOccurrence, New-MgBetaUserSettingWorkHourAndLocationOccurrence |
| PUT | `/users/{id}/settings/workHoursAndLocations/occurrences/{id}` | v1.0, beta | Application | Application |  | Set-MgUserSettingWorkHourAndLocationOccurrence, Set-MgBetaUserSettingWorkHourAndLocationOccurrence |
| DELETE | `/users/{id}/settings/workHoursAndLocations/occurrences/{id}` | v1.0, beta | Application | Application |  | Remove-MgUserSettingWorkHourAndLocationOccurrence, Remove-MgBetaUserSettingWorkHourAndLocationOccurrence |
| POST | `/users/{id}/settings/workHoursAndLocations/occurrences/setCurrentLocation` | v1.0, beta | Application | Application |  | Set-MgUserSettingWorkHourAndLocationOccurrenceCurrentLocation, Set-MgBetaUserSettingWorkHourAndLocationOccurrenceCurrentLocation |
| GET | `/users/{id}/settings/workHoursAndLocations/occurrencesView(startDateTime={id},endDateTime={id})` | v1.0, beta | Application |  | Calendars.Read.All (Application) | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/users/{id}/settings/workHoursAndLocations/recurrences` | v1.0, beta | Application |  | Calendars.Read.All (Application) | Get-MgUserSettingWorkHourAndLocationRecurrence, Get-MgBetaUserSettingWorkHourAndLocationRecurrence |
| POST | `/users/{id}/settings/workHoursAndLocations/recurrences` | v1.0, beta | Application | Application |  | New-MgUserSettingWorkHourAndLocationRecurrence, New-MgBetaUserSettingWorkHourAndLocationRecurrence |
| PUT | `/users/{id}/settings/workHoursAndLocations/recurrences/{id}` | v1.0, beta | Application | Application |  | Set-MgUserSettingWorkHourAndLocationRecurrence, Set-MgBetaUserSettingWorkHourAndLocationRecurrence |
| DELETE | `/users/{id}/settings/workHoursAndLocations/recurrences/{id}` | v1.0, beta | Application | Application |  | Remove-MgUserSettingWorkHourAndLocationRecurrence, Remove-MgBetaUserSettingWorkHourAndLocationRecurrence |

## Data it exposes

- [workPlanOccurrence](https://learn.microsoft.com/graph/api/resources/workplanoccurrence?view=graph-rest-1.0)
