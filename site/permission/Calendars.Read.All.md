# Calendars.Read.All

> Allows the app to read work hours and locations settings, recurrences, and occurrences for all users in the organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Calendars.Read.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all users' work hours and locations
- Description: Allows the app to read work hours and locations settings, recurrences, and occurrences for all users in the organization, without a signed-in user.
- ID: 470229df-a15a-4b08-9d95-8c534862b362
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/settings/workHoursAndLocations/occurrencesView(startDateTime='{id}',endDateTime='{id}')` | v1.0, beta | Application | Application |  | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/users/{id}/settings/workHoursAndLocations` | v1.0, beta | Application | Application |  | Get-MgUserSettingWorkHourAndLocation, Get-MgBetaUserSettingWorkHourAndLocation |
| GET | `/users/{id}/settings/workHoursAndLocations/occurrencesView(startDateTime={id},endDateTime={id})` | v1.0, beta | Application | Application |  | Invoke-MgViewUserSettingWorkHourAndLocationOccurrence, Invoke-MgBetaViewUserSettingWorkHourAndLocationOccurrence |
| GET | `/users/{id}/settings/workHoursAndLocations/recurrences` | v1.0, beta | Application | Application |  | Get-MgUserSettingWorkHourAndLocationRecurrence, Get-MgBetaUserSettingWorkHourAndLocationRecurrence |

## Data it exposes

- [workPlanOccurrence](https://learn.microsoft.com/graph/api/resources/workplanoccurrence?view=graph-rest-1.0)
