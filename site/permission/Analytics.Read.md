# Analytics.Read

> Allows the app to read the signed-in user's activity statistics, such as how much time the user has spent on emails, in meetings, or in chat sessions.

Source: https://graphpermissions.merill.net/permission/Analytics.Read.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read user activity statistics
- Description: Allows the app to read the signed-in user's activity statistics, such as how much time the user has spent on emails, in meetings, or in chat sessions.
- ID: e03cf23f-8056-446a-8994-7d93dfc8b50e
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/analytics/activitystatistics` | beta | Delegated | Delegated |  | Get-MgBetaUserActivityStatistics |
| GET | `/users/{id}/analytics/activitystatistics` | beta | Delegated | Delegated |  | Get-MgBetaUserActivityStatistics |

## Data it exposes

- [activityStatistics](https://learn.microsoft.com/graph/api/resources/activitystatistics?view=graph-rest-1.0)
