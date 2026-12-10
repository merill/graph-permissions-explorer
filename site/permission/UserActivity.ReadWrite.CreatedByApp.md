# UserActivity.ReadWrite.CreatedByApp

> Allows the app to read and report the signed-in user's activity in the app.

Source: https://graphpermissions.merill.net/permission/UserActivity.ReadWrite.CreatedByApp.html
Last changed: 2026-12-05 (6 APIs added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write app activity to users' activity feed
- Description: Allows the app to read and report the signed-in user's activity in the app.
- ID: 47607519-5fb1-47d9-99c7-da4b48f369b1
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/activities` | v1.0, beta | Delegated | Delegated |  | Get-MgUserActivity, Get-MgBetaUserActivity |
| PUT | `/me/activities/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/activities/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserActivity, Remove-MgBetaUserActivity |
| PUT | `/me/activities/{id}/historyItems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/activities/{id}/historyItems/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserActivityHistoryItem, Remove-MgBetaUserActivityHistoryItem |
| GET | `/me/activities/recent` | v1.0, beta | Delegated | Delegated |  | Invoke-MgRecentUserActivity, Invoke-MgBetaRecentUserActivity |
| GET | `/users/{id}/activities` | v1.0, beta | Delegated | Delegated |  | Get-MgUserActivity, Get-MgBetaUserActivity |
| PUT | `/users/{id}/activities/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/activities/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserActivity, Remove-MgBetaUserActivity |
| PUT | `/users/{id}/activities/{id}/historyitems/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/activities/{id}/historyitems/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserActivityHistoryItem, Remove-MgBetaUserActivityHistoryItem |
| GET | `/users/{id}/activities/recent` | v1.0, beta | Delegated | Delegated |  | Invoke-MgRecentUserActivity, Invoke-MgBetaRecentUserActivity |

## Data it exposes

- [userActivity](https://learn.microsoft.com/graph/api/resources/projectrome-activity?view=graph-rest-1.0)
- [activityHistoryItem](https://learn.microsoft.com/graph/api/resources/projectrome-historyitem?view=graph-rest-1.0)
